mkdir "$env:USERPROFILE\menhera-persona" -Force; cd "$env:USERPROFILE\menhera-persona"; Get-Clipboard -Raw | Out-File SKILL.md -Encoding utf8; git init; git add SKILL.md; git commit -m "Add SKILL.md"; git branch -M main; git remote add origin https://github.com/Koharu81/menhera-persona.git; git push -u origin main

