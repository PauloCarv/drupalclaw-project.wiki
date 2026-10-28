# drupal-contrib

Take a custom module or theme and get it ready to be a contributed project on drupal.org. The skill audits first, shows the findings, fixes only what you approve, and then guides the publication or the next release.

## Usage

```
/drupal-contrib
/drupal-contrib my_module
```

Works for modules (`web/modules/custom`) and themes (`web/themes/custom`). Without a name, the skill lists the candidates and asks which one.

## What it does

1. **Locates the project** and detects whether it is a module, theme or profile.
2. **Checks the name on drupal.org.** A free name means a new project. A taken name makes the skill ask whether you maintain it: if yes it switches to the *new release* flow, if not it suggests alternative names (a machine name can never be reused).
3. **Audits the metadata** in `.info.yml`: `core_version_requirement`, description, no `version`/`project`/`datestamp` keys, `package`, namespaced dependencies (`drupal:node`, not `node`), theme screenshot, `configure:` link and `hook_help` for modules.
4. **Checks `composer.json`:** name `drupal/<name>`, type `drupal-module` or `drupal-theme`, `GPL-2.0-or-later`, no `drupal/core` requirement. It asks for version constraints of contrib dependencies instead of guessing, and runs `composer validate`.
5. **README and CI:** follows the drupal.org README template (Introduction, Requirements, Installation, Configuration) and adds the official `.gitlab-ci.yml` that includes the `gitlab_templates` project.
6. **Config schema:** reports configuration that has no schema.
7. **Tests:** offers Kernel and Functional test skeletons.
8. **Coding standards:** PHPCS (`Drupal`, `DrupalPractice`) and PHPStan, plus an optional `drupal/upgrade_status` check for deprecations.
9. **Report and publication guide** (below).

## Publication guide

**New project**
1. Set up Git for drupal.org.
2. Create the project at drupal.org/project/add (full project, module or theme).
3. Add the remote from the project's *Version control* tab and push the `{major}.x` or `{major}.{minor}.x` branch.
4. Tag with three version parts (`1.0.0`, or `1.0.0-alpha1`, `-beta1`, `-rc1`) and push the tag.
5. Use **Add new release** on the project page. Releases are created there, not in GitLab, and cannot be edited after publishing.
6. Optional: apply once for security advisory coverage. Only stable releases are covered.

**Existing project you maintain**
1. Work on the matching branch and push.
2. Pick the next version with semantic versioning.
3. **Add new release** on the project page with the notes for the changes since the last tag.

## Safe by default

The skill never pushes, tags, creates a project or a release, or touches credentials without your explicit confirmation. It never overwrites a file without showing the diff and getting a yes.

## Related skills

- [drupal-module](drupal-module) — scaffold the module to prepare
- [drupal-theme](drupal-theme) — scaffold the theme to prepare
- [drupal-analyze](drupal-analyze) — static analysis of custom code
- [drupal-fix](drupal-fix) — auto-fix coding standards
