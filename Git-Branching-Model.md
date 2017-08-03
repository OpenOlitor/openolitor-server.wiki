Das OpenOlitor Branching-Modell basiert auf http://nvie.com/posts/a-successful-git-branching-model/

## OpenOlitor Git Branching Grundlagen
- Default-Branch: `prod`
- Development-Branch: `develop`
- Feature-Branch: `"""dev\/OO-\d+_\w+""".r` Bsp.: dev/OO-659_post_write_event_publishing
- Bugfix-Branch: `"""fix\/OO-\d+_\w+""".r` Bsp.: fix/OO-613_streaming_with_chunk_size
- Commit Message: `"""(?s)(OO-\d+:.+|[Mm]erge.+)""".r`

.git/hooks/commit-msg
```bash
#!/bin/sh
#
# This hook verifies that the commit message looks appropriate.
#

REGEX='(?s)(OO-\d+:.+|[Mm]erge.+)'

if ! grep -Pzo "$REGEX" "$1"; then
  echo "Aborting commit. Commit message does not match the required format." >&2
  exit 1
fi

```

## Branching
```
dev branches       develop     test-prod       fix branches       prod

                      |                                            |
                      |                                            *   Tag 2.0.0
                      | __________________________________________/|
                      |/                              ___________/ |
                      *                              /             |
       ______________/|                             *              |
      /               | ___________________________/ \____________ |
     *                |/                                          \|
     *                *                                            *   Tag 2.0.1
     *                |                                            |
      \______________ |                                            |
                     \|                                            |
                      *                                            |
                      |\__________ |                               |
                      |           \|                               |
                      |            *                               |
                      |            *<- Only Bugfixes               |
                      | __________/|\_____________________________ |
                      |/           |                              \|
                      *                                            *   Tag 2.1.0
                      |                                            |
                      |                                            |
                      v                                            v
```