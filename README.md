# Central Knowledge Base

Cross-project knowledge repository for all development work.

## Structure

- `_templates/` - Reusable templates for research, specs, architecture docs
- `research/` - Cross-project research findings (YYYY-MM-DD-topic.md)
- `specs/[project]/` - Project-specific feature specifications
- `architecture/[project]/` - Architecture documentation per project

## Usage

### For existing projects
```bash
cd ~/dev/projects/my-project
ln -nfs ~/dev/notes/specs/my-project notes
echo '!notes' >> .rgignore
```

### Create new spec
```bash
cp ~/dev/notes/_templates/spec.md ~/dev/notes/specs/[project]/[feature].md
```

### Search notes
```bash
rg "search term" ~/dev/notes/
```

## Integrated Projects

- dotfiles → specs/dotfiles/
