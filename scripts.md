```
#!/usr/bin/env python3
"""
kb_init.py - Knowledge Base Initialization Tool

Creates a new LLM Wiki-pattern knowledge base with the standard directory
structure, schema files, and optional git/qmd setup.

Usage:
    python3 kb_init.py --name my-kb --root /path/to/kb --description "My knowledge base"
    python3 kb_init.py --name my-kb --root /path/to/kb --git-url git@github.com:org/repo.git
"""

import argparse
import json
import logging
import shutil
import subprocess
import sys
import time
from datetime import datetime, timezone
from pathlib import Path
from typing import Optional

# ---------------------------------------------------------------------------
# Logging
# ---------------------------------------------------------------------------
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
logger = logging.getLogger("kb_init")

# ---------------------------------------------------------------------------
# Constants
# ---------------------------------------------------------------------------
SCRIPT_DIR = Path(__file__).resolve().parent
TEMPLATES_DIR = SCRIPT_DIR.parent / "templates"

WIKI_SUBDIRS = [
    "entities",
    "concepts",
    "topics",
    "sources",
    "analyses",
    "architecture",
    "contracts",
]

GITIGNORE_CONTENT = """\
# qmd cache and index
.qmd/
*.qmd-cache

# OS files
.DS_Store
Thumbs.db

# Node
node_modules/

# Python
__pycache__/
*.pyc
.venv/
venv/

# Editor
*.swp
*.swo
*~
.idea/
.vscode/

# Temporary
*.tmp
*.bak
"""


# ---------------------------------------------------------------------------
# Template Rendering
# ---------------------------------------------------------------------------
def render_claude_md(
    kb_name: str,
    description: str,
    code_repos_section: str = "No code repositories linked yet.",
    qmd_section: str = "qmd is not configured. Run `qmd_setup.py` to enable semantic search.",
    domain_context: str = "No domain-specific context configured yet.",
) -> str:
    """Render the CLAUDE.md schema template with provided values."""
    template_path = TEMPLATES_DIR / "kb-schema-claude.md"
    if not template_path.exists():
        logger.error("Template not found: %s", template_path)
        raise FileNotFoundError(f"Template not found: {template_path}")

    content = template_path.read_text(encoding="utf-8")
    content = content.replace("{kb-name}", kb_name)
    content = content.replace("{kb-description}", description)
    content = content.replace("{code-repos-section}", code_repos_section)
    content = content.replace("{qmd-section}", qmd_section)
    content = content.replace("{domain-context}", domain_context)
    return content


def render_kb_state(kb_name: str, kb_root: str, description: str, git_remote: Optional[str] = None) -> dict:
    """Create an initial .kb-state.json from the template."""
    template_path = TEMPLATES_DIR / "kb-state-template.json"
    if not template_path.exists():
        logger.error("Template not found: %s", template_path)
        raise FileNotFoundError(f"Template not found: {template_path}")

    with open(template_path, "r", encoding="utf-8") as f:
        state = json.load(f)

    now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    state["kb_name"] = kb_name
    state["kb_root"] = kb_root
    state["created_at"] = now
    state["last_updated"] = now
    state["description"] = description
    state["storage_type"] = "git" if git_remote else "local"
    state["git_remote"] = git_remote
    state["source_registry"] = []
    state["yuque_sources"] = []
    state["code_repos"] = []
    state["qmd"]["collection_name"] = kb_name
    state["changelog"] = [
        {
            "timestamp": now,
            "operation": "init",
            "summary": f"Initialized knowledge base '{kb_name}'",
            "pages_created": ["wiki/index.md", "wiki/overview.md"],
            "pages_updated": [],
            "source_id": None,
        }
    ]

    return state


def create_index_md(kb_name: str) -> str:
    """Generate the initial wiki/index.md content."""
    now = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    return f"""\
---
title: "{kb_name} Index"
type: index
created: {now}
updated: {now}
tags:
  - index
  - navigation
status: active
---

# {kb_name} Index

## Entities
_No entities yet._

## Concepts
_No concepts yet._

## Topics
_No topics yet._

## Sources
_No sources ingested yet._

## Analyses
_No analyses yet._

## Architecture
_No architecture pages yet._

## Contracts
_No contracts yet._
"""


def create_overview_md(kb_name: str, description: str) -> str:
    """Generate the initial wiki/overview.md content."""
    now = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    return f"""\
---
title: "{kb_name} Overview"
type: overview
created: {now}
updated: {now}
tags:
  - overview
confidence: medium
status: draft
scope: "High-level overview of the {kb_name} knowledge base"
---

# {kb_name} Overview

{description}

## Scope

_Define what this knowledge base covers here._

## Key Entities

_List key entities as they are added to the KB._

## Key Concepts

_List key concepts as they are added to the KB._

## Getting Started

1. Ingest source documents into `raw/`
2. Create wiki pages from sources
3. Build cross-references between pages
4. Use `qmd query` for semantic search (if configured)
"""


def create_log_md(kb_name: str) -> str:
    """Generate the initial log.md content."""
    now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return f"""\
# {kb_name} Activity Log

| Timestamp | Operation | Summary |
|-----------|-----------|---------|
| {now} | init | Knowledge base initialized |
"""


# ---------------------------------------------------------------------------
# Git Setup
# ---------------------------------------------------------------------------
def setup_git(kb_root: Path, git_url: Optional[str] = None) -> bool:
    """Initialize or clone a git repository at kb_root."""
    try:
        if git_url:
            logger.info("Cloning git repository: %s", git_url)
            # Clone into a temp dir, then move contents
            temp_dir = kb_root.parent / f".kb-clone-{int(time.time())}"
            result = subprocess.run(
                ["git", "clone", git_url, str(temp_dir)],
                capture_output=True, text=True, timeout=120,
            )
            if result.returncode != 0:
                logger.error("Git clone failed: %s", result.stderr)
                return False

            # Move .git directory into kb_root
            git_dir = temp_dir / ".git"
            if git_dir.exists():
                shutil.move(str(git_dir), str(kb_root / ".git"))
            shutil.rmtree(str(temp_dir), ignore_errors=True)
            logger.info("Git repository cloned successfully")
        else:
            logger.info("Initializing new git repository")
            result = subprocess.run(
                ["git", "init"],
                capture_output=True, text=True, cwd=str(kb_root), timeout=30,
            )
            if result.returncode != 0:
                logger.error("Git init failed: %s", result.stderr)
                return False
            logger.info("Git repository initialized")
        return True
    except FileNotFoundError:
        logger.warning("Git is not installed. Skipping git setup.")
        return False
    except subprocess.TimeoutExpired:
        logger.error("Git operation timed out")
        return False


# ---------------------------------------------------------------------------
# qmd Setup
# ---------------------------------------------------------------------------
def check_qmd_installed() -> bool:
    """Check if qmd CLI is available."""
    try:
        result = subprocess.run(
            ["qmd", "--version"],
            capture_output=True, text=True, timeout=10,
        )
        return result.returncode == 0
    except (FileNotFoundError, subprocess.TimeoutExpired):
        return False


def setup_qmd(kb_root: Path, kb_name: str) -> bool:
    """Run basic qmd setup if installed. For full setup, use qmd_setup.py."""
    if not check_qmd_installed():
        logger.info("qmd not installed. Skipping qmd setup.")
        return False

    try:
        # Register wiki collection
        result = subprocess.run(
            ["qmd", "collection", "add", str(kb_root / "wiki"), "--name", kb_name],
            capture_output=True, text=True, timeout=30,
        )
        if result.returncode == 0:
            logger.info("qmd collection '%s' registered", kb_name)
            return True
        else:
            logger.warning("qmd collection registration failed: %s", result.stderr)
            return False
    except subprocess.TimeoutExpired:
        logger.warning("qmd setup timed out")
        return False


# ---------------------------------------------------------------------------
# Main Init
# ---------------------------------------------------------------------------
def init_kb(
    name: str,
    root: str,
    description: str = "",
    git_url: Optional[str] = None,
    skip_qmd: bool = False,
) -> dict:
    """
    Initialize a new knowledge base.

    Args:
        name: Knowledge base name (kebab-case recommended)
        root: Absolute path for the KB root directory
        description: Brief description of the KB
        git_url: Optional git remote URL to clone
        skip_qmd: Skip qmd setup even if installed

    Returns:
        dict with initialization results
    """
    kb_root = Path(root).resolve()
    results = {
        "kb_name": name,
        "kb_root": str(kb_root),
        "created_dirs": [],
        "created_files": [],
        "git_initialized": False,
        "qmd_configured": False,
        "errors": [],
    }

    # --- Create directory structure ---
    dirs_to_create = [
        kb_root / "raw",
        kb_root / "wiki",
        kb_root / ".schema",
    ]
    for subdir in WIKI_SUBDIRS:
        dirs_to_create.append(kb_root / "wiki" / subdir)

    for dir_path in dirs_to_create:
        try:
            dir_path.mkdir(parents=True, exist_ok=True)
            results["created_dirs"].append(str(dir_path.relative_to(kb_root)))
            logger.info("Created directory: %s", dir_path.relative_to(kb_root))
        except OSError as e:
            error_msg = f"Failed to create directory {dir_path}: {e}"
            logger.error(error_msg)
            results["errors"].append(error_msg)

    # --- Generate CLAUDE.md ---
    try:
        claude_md_content = render_claude_md(name, description)
        claude_md_path = kb_root / ".schema" / "CLAUDE.md"
        claude_md_path.write_text(claude_md_content, encoding="utf-8")
        results["created_files"].append(".schema/CLAUDE.md")
        logger.info("Created .schema/CLAUDE.md")
    except Exception as e:
        error_msg = f"Failed to create CLAUDE.md: {e}"
        logger.error(error_msg)
        results["errors"].append(error_msg)

    # --- Generate .kb-state.json ---
    try:
        state = render_kb_state(name, str(kb_root), description, git_url)
        state_path = kb_root / ".kb-state.json"
        with open(state_path, "w", encoding="utf-8") as f:
            json.dump(state, f, indent=2, ensure_ascii=False)
        results["created_files"].append(".kb-state.json")
        logger.info("Created .kb-state.json")
    except Exception as e:
        error_msg = f"Failed to create .kb-state.json: {e}"
        logger.error(error_msg)
        results["errors"].append(error_msg)

    # --- Generate wiki/index.md ---
    try:
        index_content = create_index_md(name)
        index_path = kb_root / "wiki" / "index.md"
        index_path.write_text(index_content, encoding="utf-8")
        results["created_files"].append("wiki/index.md")
        logger.info("Created wiki/index.md")
    except Exception as e:
        error_msg = f"Failed to create wiki/index.md: {e}"
        logger.error(error_msg)
        results["errors"].append(error_msg)

    # --- Generate wiki/overview.md ---
    try:
        overview_content = create_overview_md(name, description)
        overview_path = kb_root / "wiki" / "overview.md"
        overview_path.write_text(overview_content, encoding="utf-8")
        results["created_files"].append("wiki/overview.md")
        logger.info("Created wiki/overview.md")
    except Exception as e:
        error_msg = f"Failed to create wiki/overview.md: {e}"
        logger.error(error_msg)
        results["errors"].append(error_msg)

    # --- Generate log.md ---
    try:
        log_content = create_log_md(name)
        log_path = kb_root / "log.md"
        log_path.write_text(log_content, encoding="utf-8")
        results["created_files"].append("log.md")
        logger.info("Created log.md")
    except Exception as e:
        error_msg = f"Failed to create log.md: {e}"
        logger.error(error_msg)
        results["errors"].append(error_msg)

    # --- Generate .gitignore ---
    try:
        gitignore_path = kb_root / ".gitignore"
        gitignore_path.write_text(GITIGNORE_CONTENT, encoding="utf-8")
        results["created_files"].append(".gitignore")
        logger.info("Created .gitignore")
    except Exception as e:
        error_msg = f"Failed to create .gitignore: {e}"
        logger.error(error_msg)
        results["errors"].append(error_msg)

    # --- Git setup ---
    results["git_initialized"] = setup_git(kb_root, git_url)

    # --- qmd setup ---
    if not skip_qmd:
        results["qmd_configured"] = setup_qmd(kb_root, name)
        # Update state file with qmd status
        try:
            state_path = kb_root / ".kb-state.json"
            if state_path.exists():
                with open(state_path, "r", encoding="utf-8") as f:
                    state = json.load(f)
                state["qmd"]["installed"] = results["qmd_configured"]
                with open(state_path, "w", encoding="utf-8") as f:
                    json.dump(state, f, indent=2, ensure_ascii=False)
        except Exception as e:
            logger.warning("Failed to update qmd status in state file: %s", e)

    return results


def print_summary(results: dict) -> None:
    """Print a formatted summary of initialization results."""
    print("\n" + "=" * 60)
    print(f"  Knowledge Base Initialized: {results['kb_name']}")
    print("=" * 60)
    print(f"\n  Root: {results['kb_root']}")
    print(f"\n  Directories created: {len(results['created_dirs'])}")
    for d in results["created_dirs"]:
        print(f"    - {d}/")
    print(f"\n  Files created: {len(results['created_files'])}")
    for f in results["created_files"]:
        print(f"    - {f}")
    print(f"\n  Git: {'Yes' if results['git_initialized'] else 'No'}")
    print(f"  qmd: {'Configured' if results['qmd_configured'] else 'Not configured'}")
    if results["errors"]:
        print(f"\n  Errors ({len(results['errors'])}):")
        for err in results["errors"]:
            print(f"    ! {err}")
    print("\n" + "=" * 60)
    print("  Next steps:")
    print("    1. Add source documents to raw/")
    print("    2. Run qmd_setup.py for full search setup (if needed)")
    print("    3. Start ingesting sources into wiki pages")
    print("=" * 60 + "\n")


# ---------------------------------------------------------------------------
# CLI Entry Point
# ---------------------------------------------------------------------------
def main() -> None:
    parser = argparse.ArgumentParser(
        description="Initialize a new LLM Wiki-pattern knowledge base",
    )
    parser.add_argument(
        "--name", required=True,
        help="Knowledge base name (kebab-case recommended, e.g. 'payment-channels')",
    )
    parser.add_argument(
        "--root", required=True,
        help="Root directory path for the knowledge base",
    )
    parser.add_argument(
        "--description", default="",
        help="Brief description of the knowledge base",
    )
    parser.add_argument(
        "--git-url", default=None,
        help="Git remote URL to clone (optional; if omitted, runs git init)",
    )
    parser.add_argument(
        "--skip-qmd", action="store_true",
        help="Skip qmd setup even if installed",
    )

    args = parser.parse_args()

    try:
        results = init_kb(
            name=args.name,
            root=args.root,
            description=args.description,
            git_url=args.git_url,
            skip_qmd=args.skip_qmd,
        )
        print_summary(results)

        if results["errors"]:
            sys.exit(1)

    except FileNotFoundError as e:
        logger.error("File not found: %s", e)
        sys.exit(1)
    except Exception as e:
        logger.error("Unexpected error: %s", e, exc_info=True)
        sys.exit(1)


if __name__ == "__main__":
    main()
```

```
#!/usr/bin/env python3
"""
qmd_setup.py - qmd Integration Setup for Knowledge Bases

Registers wiki and raw collections with qmd, adds context annotations,
and runs initial embedding. Updates .kb-state.json with qmd status.

Usage:
    python3 qmd_setup.py --kb-root /path/to/kb --kb-name my-kb
    python3 qmd_setup.py --kb-root /path/to/kb --kb-name my-kb --force
"""

import argparse
import json
import logging
import subprocess
import sys
from datetime import datetime, timezone
from pathlib import Path
from typing import Optional

# ---------------------------------------------------------------------------
# Logging
# ---------------------------------------------------------------------------
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
logger = logging.getLogger("qmd_setup")

# ---------------------------------------------------------------------------
# Constants
# ---------------------------------------------------------------------------
COMMAND_TIMEOUT = 60
STATE_FILE_NAME = ".kb-state.json"


# ---------------------------------------------------------------------------
# Helpers
# ---------------------------------------------------------------------------
def run_command(args: list[str], timeout: int = COMMAND_TIMEOUT) -> tuple[int, str, str]:
    """Run a shell command and return (returncode, stdout, stderr)."""
    try:
        result = subprocess.run(
            args,
            capture_output=True,
            text=True,
            timeout=timeout,
        )
        return result.returncode, result.stdout.strip(), result.stderr.strip()
    except FileNotFoundError:
        return -1, "", f"Command not found: {args[0]}"
    except subprocess.TimeoutExpired:
        return -2, "", f"Command timed out after {timeout}s: {' '.join(args)}"


def check_qmd_installed() -> tuple[bool, str]:
    """
    Check if qmd CLI is available and return version info.

    Returns:
        (is_installed, version_string)
    """
    code, stdout, stderr = run_command(["qmd", "--version"])
    if code == 0:
        version = stdout or stderr  # some CLIs output version to stderr
        logger.info("qmd found: %s", version)
        return True, version
    elif code == -1:
        logger.error("qmd is not installed. Install it first: https://github.com/qmd/qmd")
        return False, ""
    else:
        logger.error("qmd check failed: %s", stderr)
        return False, ""


def load_kb_state(kb_root: Path) -> Optional[dict]:
    """Load .kb-state.json from the KB root."""
    state_path = kb_root / STATE_FILE_NAME
    if not state_path.exists():
        logger.warning("State file not found: %s", state_path)
        return None
    try:
        with open(state_path, "r", encoding="utf-8") as f:
            return json.load(f)
    except json.JSONDecodeError as e:
        logger.error("Failed to parse state file: %s", e)
        return None


def save_kb_state(kb_root: Path, state: dict) -> bool:
    """Save .kb-state.json to the KB root."""
    state_path = kb_root / STATE_FILE_NAME
    try:
        with open(state_path, "w", encoding="utf-8") as f:
            json.dump(state, f, indent=2, ensure_ascii=False)
        logger.info("Updated %s", state_path)
        return True
    except OSError as e:
        logger.error("Failed to save state file: %s", e)
        return False


def count_markdown_files(directory: Path) -> int:
    """Count .md files in a directory (recursive)."""
    if not directory.exists():
        return 0
    return len(list(directory.rglob("*.md")))


# ---------------------------------------------------------------------------
# Collection Management
# ---------------------------------------------------------------------------
def register_collection(
    collection_path: Path,
    collection_name: str,
    force: bool = False,
) -> tuple[bool, str]:
    """
    Register a directory as a qmd collection.

    Args:
        collection_path: Path to the directory to register
        collection_name: Name for the collection
        force: If True, re-register even if collection exists

    Returns:
        (success, message)
    """
    if not collection_path.exists():
        msg = f"Collection path does not exist: {collection_path}"
        logger.error(msg)
        return False, msg

    # Check if collection already exists
    if not force:
        code, stdout, _ = run_command(["qmd", "collection", "list"])
        if code == 0 and collection_name in stdout:
            msg = f"Collection '{collection_name}' already registered. Use --force to re-register."
            logger.info(msg)
            return True, msg

    # Remove existing collection if forcing
    if force:
        logger.info("Force mode: removing existing collection '%s'", collection_name)
        run_command(["qmd", "collection", "remove", "--name", collection_name])

    # Register the collection
    code, stdout, stderr = run_command([
        "qmd", "collection", "add",
        str(collection_path),
        "--name", collection_name,
    ])

    if code == 0:
        msg = f"Collection '{collection_name}' registered at {collection_path}"
        logger.info(msg)
        return True, msg
    else:
        # Handle "already exists" as a non-fatal case
        if "already exists" in stderr.lower() or "already exists" in stdout.lower():
            msg = f"Collection '{collection_name}' already exists"
            logger.info(msg)
            return True, msg
        msg = f"Failed to register collection '{collection_name}': {stderr}"
        logger.error(msg)
        return False, msg


def add_context_annotation(collection_name: str, key: str, value: str) -> bool:
    """Add a context annotation to a qmd collection."""
    code, _, stderr = run_command([
        "qmd", "context", "add",
        "--collection", collection_name,
        "--key", key,
        "--value", value,
    ])
    if code == 0:
        logger.info("Added context '%s' to collection '%s'", key, collection_name)
        return True
    else:
        logger.warning("Failed to add context '%s': %s", key, stderr)
        return False


def run_embed(collection_name: str) -> tuple[bool, str]:
    """Run qmd embed for a collection to build/update the search index."""
    logger.info("Running qmd embed for collection '%s'...", collection_name)
    code, stdout, stderr = run_command(
        ["qmd", "embed", "--collection", collection_name],
        timeout=300,  # embedding can take a while
    )
    if code == 0:
        msg = f"Embedding complete for '{collection_name}'"
        logger.info(msg)
        return True, stdout or msg
    else:
        msg = f"Embedding failed for '{collection_name}': {stderr}"
        logger.error(msg)
        return False, msg


# ---------------------------------------------------------------------------
# Main Setup
# ---------------------------------------------------------------------------
def setup_qmd(
    kb_root: str,
    kb_name: str,
    force: bool = False,
) -> dict:
    """
    Full qmd integration setup for a knowledge base.

    Args:
        kb_root: Absolute path to the KB root directory
        kb_name: Knowledge base name (used as collection name)
        force: Force re-registration of existing collections

    Returns:
        dict with setup results
    """
    kb_path = Path(kb_root).resolve()
    wiki_path = kb_path / "wiki"
    raw_path = kb_path / "raw"

    results = {
        "kb_name": kb_name,
        "kb_root": str(kb_path),
        "qmd_installed": False,
        "qmd_version": "",
        "wiki_collection": {"registered": False, "name": kb_name, "message": ""},
        "raw_collection": {"registered": False, "name": f"{kb_name}-raw", "message": ""},
        "context_annotations": [],
        "embed_wiki": {"success": False, "message": ""},
        "embed_raw": {"success": False, "message": ""},
        "errors": [],
    }

    # --- Check qmd installation ---
    installed, version = check_qmd_installed()
    results["qmd_installed"] = installed
    results["qmd_version"] = version
    if not installed:
        results["errors"].append("qmd is not installed")
        return results

    # --- Validate KB root ---
    if not kb_path.exists():
        results["errors"].append(f"KB root does not exist: {kb_path}")
        return results

    # --- Register wiki collection ---
    success, msg = register_collection(wiki_path, kb_name, force)
    results["wiki_collection"]["registered"] = success
    results["wiki_collection"]["message"] = msg
    if not success:
        results["errors"].append(f"Wiki collection registration failed: {msg}")

    # --- Register raw collection ---
    raw_name = f"{kb_name}-raw"
    success, msg = register_collection(raw_path, raw_name, force)
    results["raw_collection"]["registered"] = success
    results["raw_collection"]["name"] = raw_name
    results["raw_collection"]["message"] = msg
    if not success:
        results["errors"].append(f"Raw collection registration failed: {msg}")

    # --- Add context annotations ---
    annotations = {
        "description": f"Knowledge base: {kb_name}",
        "wiki_structure": "entities/, concepts/, topics/, sources/, analyses/, architecture/, contracts/",
        "page_format": "Markdown with YAML frontmatter and Obsidian wikilinks",
        "naming_convention": "kebab-case file names",
    }

    if results["wiki_collection"]["registered"]:
        for key, value in annotations.items():
            ok = add_context_annotation(kb_name, key, value)
            results["context_annotations"].append({
                "collection": kb_name, "key": key, "success": ok,
            })

    if results["raw_collection"]["registered"]:
        raw_annotations = {
            "description": f"Raw source documents for {kb_name}",
            "content_type": "Immutable source documents (do not modify)",
        }
        for key, value in raw_annotations.items():
            ok = add_context_annotation(raw_name, key, value)
            results["context_annotations"].append({
                "collection": raw_name, "key": key, "success": ok,
            })

    # --- Run embedding if collections have content ---
    wiki_file_count = count_markdown_files(wiki_path)
    raw_file_count = count_markdown_files(raw_path)

    if results["wiki_collection"]["registered"] and wiki_file_count > 0:
        success, msg = run_embed(kb_name)
        results["embed_wiki"] = {"success": success, "message": msg, "file_count": wiki_file_count}
    else:
        results["embed_wiki"]["message"] = f"Skipped: {wiki_file_count} files in wiki/"

    if results["raw_collection"]["registered"] and raw_file_count > 0:
        success, msg = run_embed(raw_name)
        results["embed_raw"] = {"success": success, "message": msg, "file_count": raw_file_count}
    else:
        results["embed_raw"]["message"] = f"Skipped: {raw_file_count} files in raw/"

    # --- Update .kb-state.json ---
    state = load_kb_state(kb_path)
    if state:
        now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
        state["qmd"]["installed"] = True
        state["qmd"]["collection_name"] = kb_name
        if results["embed_wiki"].get("success"):
            state["qmd"]["last_embed_at"] = now
        state["last_updated"] = now

        # Append to changelog
        state.setdefault("changelog", []).append({
            "timestamp": now,
            "operation": "init",
            "summary": f"Configured qmd integration (wiki: {kb_name}, raw: {raw_name})",
            "pages_created": [],
            "pages_updated": [],
            "source_id": None,
        })

        save_kb_state(kb_path, state)

    return results


def print_summary(results: dict) -> None:
    """Print a formatted summary of qmd setup results."""
    print("\n" + "=" * 60)
    print(f"  qmd Setup Complete: {results['kb_name']}")
    print("=" * 60)
    print(f"\n  KB Root: {results['kb_root']}")
    print(f"  qmd Version: {results['qmd_version'] or 'N/A'}")

    print("\n  Collections:")
    wiki = results["wiki_collection"]
    print(f"    wiki ({wiki['name']}): {'OK' if wiki['registered'] else 'FAILED'}")
    print(f"      {wiki['message']}")
    raw = results["raw_collection"]
    print(f"    raw  ({raw['name']}): {'OK' if raw['registered'] else 'FAILED'}")
    print(f"      {raw['message']}")

    annotations = results["context_annotations"]
    if annotations:
        ok_count = sum(1 for a in annotations if a["success"])
        print(f"\n  Context Annotations: {ok_count}/{len(annotations)} applied")

    print(f"\n  Embedding:")
    print(f"    wiki: {results['embed_wiki']['message']}")
    print(f"    raw:  {results['embed_raw']['message']}")

    if results["errors"]:
        print(f"\n  Errors ({len(results['errors'])}):")
        for err in results["errors"]:
            print(f"    ! {err}")

    print("\n" + "=" * 60)
    print("  Usage:")
    print(f"    qmd query \"your question\" -c {results['kb_name']}")
    print(f"    qmd embed --collection {results['kb_name']}")
    print("=" * 60 + "\n")


# ---------------------------------------------------------------------------
# CLI Entry Point
# ---------------------------------------------------------------------------
def main() -> None:
    parser = argparse.ArgumentParser(
        description="Set up qmd integration for a knowledge base",
    )
    parser.add_argument(
        "--kb-root", required=True,
        help="Root directory path of the knowledge base",
    )
    parser.add_argument(
        "--kb-name", required=True,
        help="Knowledge base name (used as qmd collection name)",
    )
    parser.add_argument(
        "--force", action="store_true",
        help="Force re-registration of existing collections",
    )

    args = parser.parse_args()

    try:
        results = setup_qmd(
            kb_root=args.kb_root,
            kb_name=args.kb_name,
            force=args.force,
        )
        print_summary(results)
        print(json.dumps(results, indent=2, ensure_ascii=False))

        if results["errors"]:
            sys.exit(1)

    except Exception as e:
        logger.error("Unexpected error: %s", e, exc_info=True)
        sys.exit(1)


if __name__ == "__main__":
    main()

```