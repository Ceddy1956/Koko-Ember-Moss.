# kokoAI
## License & Attributions

Koko is a personal, browser-based grief-support and emotional-reflection chatbot presented in a cozy forest-campfire environment. It is designed to offer a gentle conversational space for users to express feelings, choose the kind of support they want, and engage with small comforting activities.
Important: Koko is an experimental, supplementary emotional-support tool. It is not a therapist, medical service, crisis service, or replacement for professional mental-health care. Its responses may be inaccurate, incomplete, repetitive, or inappropriate. Do not rely on it for urgent or high-risk situations.


Project goals
- Create a calm, approachable space for emotional expression.
- Make supportive conversation feel less clinical through a cozy companion and environment.
- Offer user choice between listening, comfort, reflection, and distraction.
- Explore context-sensitive, emotion-aware dialogue using dialogue examples and lightweight conversational logic.
- Keep privacy controls visible and give users control over optional local memory and conversation data.
Features in the current prototype
- Koko companion and Forest Campfire setting with ambient visuals and cozy interactions.
- Support preferences: Just listen, Comfort, Help me reflect, or A distraction.
- Conversation and quick prompts for venting, daily-care check-ins, campfire activities, letters, and companion interactions.
- Personality and emotion indicators in the interface.
- Dialogue retrieval and rule-based response logic using research dialogue examples and heuristics. This is not a standalone large language model.
- Conversation context handling intended to use recent turns to help interpret follow-ups.
- Optional personal memory: users can opt in to saving general details, review them, and clear them. Memory is stored locally in the browser/device.
- Conversation controls: export the current conversation and clear the conversation.
- PersonaChat retrieval library: loads a curated validation split online and caches it in IndexedDB for reuse in that browser, including offline use after successful caching.
- Optional external AI backend: users may configure their own server endpoint for complex non-crisis messages. When enabled, the app may send the message, up to eight recent turns, and relevant saved details to that endpoint. The backend is not included with this HTML file.

How to run
1. Download or copy the Koko HTML file to your computer.
2. Open it in a modern browser such as Chrome, Edge, or Firefox.
3. For the local dialogue experience, no separate installation is required.
4. An internet connection is needed for the first PersonaChat data load and for any configured remote backend.
5. After PersonaChat has loaded and cached successfully, its cached examples may remain available in that browser offline.
The project is currently a single-page HTML application with its interface, styles, and client-side JavaScript in one file.

Privacy notes
- Without a configured external backend, Koko's basic conversational processing runs in the browser.
- The app states that chat messages are kept in the page session rather than saved as permanent chat history by default.
- If the user opts in, general details may be stored locally in that browser/device. Users can review or clear saved details.
- PersonaChat examples are cached locally in IndexedDB after loading.
- If an external backend is configured, complex non-crisis messages may be sent to that server along with up to eight recent conversation turns and relevant saved details. Review the server's privacy practices before connecting.
- Do not enter passwords, identifying information, or highly sensitive personal details, especially on shared devices.
- Browser-local storage is not the same as secure clinical data storage; users sharing a device or browser profile should take care.
Research datasets and attribution
The app references or uses data-derived material from the following research resources. Each source retains its own terms; verify the original dataset card, paper, and license before redistributing the app or any data.
- ESConv — emotional-support conversation dataset; the app identifies it as CC BY-NC 4.0.
- EmpatheticDialogues — empathetic conversation dataset.
- DailyDialog / EMNLP DailyDialog — everyday multi-turn dialogue dataset.
- GoEmotions — emotion-labeling research dataset; the app uses a derived lexical resource from supplied train/dev/test data.
- MultiWOZ 2.2 — the app uses a compact schema-derived ontology and local state tracker, not the full dialogue corpus.
- PersonaChat — a curated validation split is loaded from a pinned dataset mirror. PersonaChat is used as dialogue examples; the app says it filters persona biography statements rather than adopting fictional user biographies.
Dataset licenses and redistribution requirements may differ. Keep attribution and license notices with the app, and consult upstream sources before publishing a build that embeds or downloads these resources.

Known limitations
- Koko uses a combination of rules, heuristics, emotion cues, context tracking, and retrieved dialogue examples; it does not understand users the way a human listener does.
- Emotion detection and interpretation of ambiguous or indirect messages can be wrong.
- Context tracking is limited and may lose track of long, complex, or multi-topic conversations.
- Retrieved responses may not fit the user's exact situation and can sound repetitive or generic.
- The system cannot reliably assess a person's mental-health condition or determine clinical risk.
- Crisis keyword handling is not a dependable crisis assessment or emergency intervention.
- The optional AI backend's quality, security, uptime, and privacy depend on the external server configured by the user.
- The current HTML prototype has not, by itself, established clinical effectiveness or therapeutic benefit. Such claims would require appropriate research, ethical review, and validated evaluation.
Responsible-use guidance
- Treat Koko as a companion for reflection, not professional treatment.
- Users should be free to stop, skip prompts, or choose distraction instead of discussing painful topics.
- Avoid pressuring users to disclose personal grief details.
- For  urgent danger or a crisis, contact local emergency services or a trusted person/professional directly; do not rely on chatbot responses.
- If studying Koko with participants, obtain instructor/adviser guidance and appropriate ethics approval, informed consent, privacy protections, and a participant-safety plan.


This is a future research direction, not a claim that the prototype has already been academically validated.
License and credits
The app's interface text identifies the Koko character, Ember & Moss Sanctuary design, procedural artwork, audio synthesizer, and application code as dedicated to the public domain under CC0 1.0 Universal. Research datasets and derived resources are not automatically covered by CC0 and remain subject to their respective upstream licenses.
Development status
Koko is an evolving personal prototype. Features, dialogue behavior, dataset integrations, and privacy details may change between builds. This README describes the reviewed Koko 3.9 HTML build and should be updated alongside future releases.
 
