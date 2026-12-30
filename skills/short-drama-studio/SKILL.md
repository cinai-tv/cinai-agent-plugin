---
name: short-drama-studio
description: "Use when the user wants a story made into video: a short drama, an episode, a script, or character sheets that keep the same cast across shots. Runs as a CinAI agent task the user can follow and continue."
---

# Short Drama Studio

1. Agree the scope. Ask only for what is missing: the idea or the script, how many episodes, seconds per episode, aspect ratio and spoken language. Suggest one short episode first.
2. Find the recipe. Call `list_skills` with the `query` "short drama" or "character sheet", then `get_skill` for the one you need. It explains how the steps chain. Use the slug it returns; never guess one.
3. Write first. With no script yet, call `start_task` with the script-writing skill, the `brief` and a new `idempotency_key`. Show the user the script and let them change it before any video is made.
4. Film it. Tell the user that filming spends credits as it works and get a yes. Then call `start_task` with `continue_task_id` set to the task that wrote the script, the filming skill and the episode or scenes to film. For photos of people or products to match, call `upload_file` first and pass the URLs in `image_urls`.
5. Follow it. Poll `get_task`. When the status is `waiting_for_answer`, show the question and its options and send the user's choice with `answer_question`. If it is `interrupted`, continue it with `continue_task_id`.
6. Come back later. Filming can take a long time. Call `list_tasks` to find the task again in a new conversation, then `get_task` for its progress and files.

Call `cancel_task` only if the user asks to stop.
