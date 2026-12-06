# Crew

Fermata DE holds this desk.

Clef and Tacet are not on this job.

## Hold

- Host `srv1518404` stays as it is. System Node is v18.19.1. Do not replace it.
- Do not run the OpenClaw stock installer on that host. On apt it installs Node 24 over the system package.
- Do not run `clawhub skill publish` again from that host. The listing is already public.
- A gateway, if it is added later, goes in a private prefix or a container. Fermata DE checks that the system Node is still v18.19.1 before and after.
- Gateway port stays local. Do not publish port 18789.

## Already done

- Skill: https://clawhub.ai/freeemc2/skills/osint-desk
- Owner `freeemc2`, slug `osint-desk`, category Research, registry version 0.1.0
- Source: `skills/osint-desk/`
