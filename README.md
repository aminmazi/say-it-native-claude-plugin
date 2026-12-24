# Say It Native for Claude

Say It Native helps people who have moved to a new country speak its language the way locals do. The first course teaches everyday Australian English to Persian speakers.

This plugin lets Claude teach you from your own Say It Native account. Claude reads your level and the situations you chose to practise, role-plays everyday situations with you, corrects you gently and explains in your own language. When you learn a phrase worth keeping, Claude can save it as a practice card, with your own mistake on it when it came from one. Spaced repetition brings your cards back for review at the right time, in the Say It Native app or with Claude: a review you do here counts in the app.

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
- "Review my due Say It Native cards with me, and record how I did."
- "Quiz me on the Say It Native cards I keep getting wrong."
- "Role-play a chat with a new coworker and correct my mistakes."
- "How would a local say this? Save it to my cards."
- "Listen in while I talk with my neighbour, and only speak up when I get a line wrong."

## Role-play out loud

Ask for a role-play, or pick the connector's `role_play` prompt. Claude sets the scene and shows who is who and the phrases to try. Switch on Claude's voice mode to say your lines out loud: Claude plays the other person the way locals talk and checks each of your lines. When you stop, you get a recap of your corrections, with the phrases worth keeping one tap away from your cards.

## Listen in on a real conversation

Ask Claude to listen in while you talk with someone, or pick the connector's `listen_in` prompt. Tell the other person that an AI is listening, and go on only if they are fine with it. Then switch on Claude's voice mode and put the phone between you. Claude is asked to stay quiet while your lines are natural, to say only the better line when one is not, and never to correct the other person. When you are done, it goes over your mistakes and offers cards made from them.

Voice modes are made for one person talking to Claude, so it may sometimes speak when it should not. You can also paste a chat or a transcript afterwards, or tell Claude what you said: it goes over your lines only.

## Review your cards here

Ask Claude to review your due cards. It gives you a sentence in your own language, waits for you to say it, checks your line and then shows the answer. At the end of a short round it records how you did, and the app schedules each card's next review, as if you had reviewed it there. A card that is not due yet is extra practice and changes nothing.

Tell Claude when you have learned a card and do not want to be asked again. You can bring it back in the app.

## What Claude can read and change

Claude uses nine tools, and only for your own account:

- `get_learner_profile` reads your course (the languages), your level, the situations you chose to practise, today's numbers of due and new cards, how many more cards you can save today, and your plan (free or premium).
- `find_cards` searches the Say It Native catalogue of reviewed phrases and practice sentences.
- `list_my_cards` reads your own cards (recent ones, ones due for review, or ones you often get wrong): each card's expression, gloss and example sentence, when it is next due, how often you forgot it, whether AI wrote it, whether it came from your own conversation, the mistake it came from (if there is one), and whether you marked it as learned or hid it.
- `record_reviews` records how you did on the cards Claude asked you, and marks a card as learned when you say so. The app schedules the next review. A card that is not due changes nothing.
- `save_cards` adds cards to your account, and example sentences or your mistake to a card. Claude asks you first, unless you asked it to save.
- `delete_card` deletes a card that AI made for you, here or in the app, only when you ask and after Claude confirms which one. Cards from the catalogue cannot be deleted; you can hide one in the app.
- `start_role_play` sets up a role-play: the closest situation of your course, catalogue phrases that fit it, and your own cards of that situation that are due or often forgotten.
- `start_listen_in` sets up listening in: it gives Claude the method and your level and languages. It reads and keeps nothing of your conversation.
- `end_role_play` checks the corrections and the cards worth keeping at the end of a role-play or a conversation Claude listened in on, without saving anything: you choose which to keep.

That is all the tools return about you: not your email, your name or any payment details. Claude cannot see or change anyone else's cards, and it cannot change the catalogue. Cards saved this way go through the same checks as cards made in the app. You can save up to 50 cards a day this way; the limit is shared with the app's other cards made by AI. The connector never returns or saves crude expressions.

Say It Native receives only what these tools send: your search text, a role-play's situation and scene, a line on what a conversation Claude listens in on is about, the corrections and suggested cards at the end of either (all checked and sent straight back, not kept), the cards to save or delete, and how you did on the cards it asked you. When a card comes from a mistake of yours, what you said, the right line and a short note are kept with that card, until a newer mistake takes their place or the card is deleted. How you did is kept with your other reviews.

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
