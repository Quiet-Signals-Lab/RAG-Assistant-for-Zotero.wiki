# I deleted a profile in Settings and now the app won't start.

You most likely deleted the only profile there was, which makes the app crash. You can create a default profile by running the following command in the terminal.

On Linux (in Terminal): 
```
mkdir -p ~/.zotero-llm/profiles/default/chroma && echo '{"id":"default","name":"Default Profile","description":"","createdAt":"'$(date -u +"%Y-%m-%dT%H:%M:%S")'Z","updatedAt":"'$(date -u +"%Y-%m-%dT%H:%M:%S")'Z","version":"1.0"}' > ~/.zotero-llm/profiles/default/profile.json && echo '{}' > ~/.zotero-llm/profiles/default/settings.json && echo '{"sessions":{},"currentSessionId":null}' > ~/.zotero-llm/profiles/default/sessions.json && echo '{"activeProfileId":"default"}' > ~/.zotero-llm/active_profile.json
```

On macOS (in Terminal): 
```
mkdir -p ~/.zotero-llm/profiles/default/chroma && echo '{"id":"default","name":"Default Profile","description":"","createdAt":"'$(date -u +"%Y-%m-%dT%H:%M:%S")'Z","updatedAt":"'$(date -u +"%Y-%m-%dT%H:%M:%S")'Z","version":"1.0"}' > ~/.zotero-llm/profiles/default/profile.json && echo '{}' > ~/.zotero-llm/profiles/default/settings.json && echo '{"sessions":{},"currentSessionId":null}' > ~/.zotero-llm/profiles/default/sessions.json && echo '{"activeProfileId":"default"}' > ~/.zotero-llm/active_profile.json
```

On Windows (in PowerShell - press Win+X and select "Windows PowerShell"): 
```
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.zotero-llm\profiles\default\chroma" | Out-Null; $timestamp = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ss") + "Z"; Set-Content -Path "$env:USERPROFILE\.zotero-llm\profiles\default\profile.json" -Value "{`"id`":`"default`",`"name`":`"Default Profile`",`"description`":`"`",`"createdAt`":`"$timestamp`",`"updatedAt`":`"$timestamp`",`"version`":`"1.0`"}"; Set-Content -Path "$env:USERPROFILE\.zotero-llm\profiles\default\settings.json" -Value "{}"; Set-Content -Path "$env:USERPROFILE\.zotero-llm\profiles\default\sessions.json" -Value "{`"sessions`":{},`"currentSessionId`":null}"; Set-Content -Path "$env:USERPROFILE\.zotero-llm\active_profile.json" -Value "{`"activeProfileId`":`"default`"}"
```

After running the appropriate command for your platform, restart the application.


