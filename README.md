# Say It Native for Claude

Say It Native helps people who have moved to a new country speak its language the way locals do. The first course teaches everyday Australian English to Persian speakers.

This plugin lets Claude teach you from your own Say It Native account. Claude reads your level and the situations you chose to practise, role-plays everyday situations with you, corrects you gently and explains in your own language. When you learn a phrase worth keeping, Claude can save it as a practice card. Your cards wait in the Say It Native app, where spaced repetition brings them back for review at the right time.

What Say It Native finds shows up in the chat as cards you can tap: hear a phrase, reveal an answer, save a card or open the app.

## What you need

- A free Say It Native account with a course chosen. Sign up at [sayitnative.com](https://sayitnative.com/en).
- Claude, with this plugin added and its Say It Native connector connected.

## Connect

1. Add the plugin, then connect the Say It Native connector.
2. A Say It Native page opens. Sign in with your email code or Google.
3. Check what Claude will be allowed to do, then choose Allow.

## Start a lesson

Say "Start a lesson", or pick the connector's `start_lesson` prompt where Claude lists prompts. You can also ask straight away:

- "Start a Say It Native lesson at my level."
- "Quiz me on the Say It Native cards I keep getting wrong."
- "Role-play a chat with a new coworker and correct my mistakes."
- "How would a local say this? Save it to my cards."

## Role-play out loud

Ask for a role-play, or pick the connector's `role_play` prompt. Claude sets the scene and shows who is who and the phrases to try. Switch on Claude's voice mode to say your lines out loud: Claude plays the other person the way locals talk and checks each of your lines. When you stop, you get a recap of your corrections, with the phrases worth keeping one tap away from your cards.

## What Claude can read and change

Claude uses seven tools, and only for your own account:

- `get_learner_profile` reads your course (the languages), your level, the situations you chose to practise, today's numbers of due and new cards, how many more cards you can save today, and your plan (free or premium).
- `find_cards` searches the Say It Native catalogue of reviewed phrases and practice sentences.
- `list_my_cards` reads your own cards (recent ones, ones due for review, or ones you often get wrong): each card's expression, gloss and example sentence, when it is next due, how often you forgot it, and whether AI wrote it.
- `save_cards` adds cards to your account. Claude asks you first, unless you asked it to save.
- `delete_card` deletes a card that AI made for you, here or in the app, only when you ask and after Claude confirms which one. Cards from the catalogue cannot be deleted; you can hide one in the app.
- `start_role_play` sets up a role-play: the closest situation of your course, catalogue phrases that fit it, and your own cards of that situation that are due or often forgotten.
- `end_role_play` checks the corrections and the cards worth keeping at the end of a role-play, without saving anything: you choose which to keep.

That is all the tools return about you: not your email, your name or any payment details. Claude cannot see or change anyone else's cards, and it cannot change the catalogue. Cards saved this way go through the same checks as cards made in the app. You can save up to 50 cards a day this way; the limit is shared with the app's other cards made by AI. The connector never returns or saves crude expressions.

Say It Native receives only what these tools send: your search text, a role-play's situation and scene, its corrections and suggested cards (checked and sent straight back, not kept), and the cards to save or delete. Reviews happen in the app: practising in the chat does not count as a review and does not change when a card comes back.

## Disconnect

Open your account page in the Say It Native app and choose Disconnect under Connected assistants. You can also remove the connector in Claude's settings.

## Troubleshooting

- **Claude can't reach Say It Native, or asks you to sign in again.** Reconnect the connector and sign in.
- **Claude says you have no course.** Open the Say It Native app and choose a course, then start again.
- **A card was not saved.** Claude tells you why. If today's limit is reached, you can save more tomorrow.

## Privacy and support

- Privacy policy: [sayitnative.com/en/legal/privacy](https://sayitnative.com/en/legal/privacy)
- Terms: [sayitnative.com/en/legal/terms](https://sayitnative.com/en/legal/terms)
- Support: [sayitnative.com/en/support](https://sayitnative.com/en/support) or hello@sayitnative.com

## License

MIT. See [LICENSE](LICENSE).
