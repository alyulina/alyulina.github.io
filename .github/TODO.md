PhD defense page (`phd-defense/`):

Edit the text in `_drafts/phd-defense/content.html` (an English and a Russian part, each with a calendar block), then run `python3 _scripts/encrypt_phd-defense.py` and commit `phd-defense/index.html`. The opening paragraph (both languages) is not locked: it is in `phd-defense/index.html` itself.

Before sending invitations:

- [ ] Fill in the placeholders in both parts and both calendar blocks: intro, thesis title, abstract and chapters, date, time, room, chair, Zoom link and passcode.
- [ ] Check the St Petersburg time (11 hours ahead of Stanford in winter, 10 in summer) and "add to calendar" on an iPhone and an Android phone.
- [ ] Translate the title, abstract and chapters into Russian and decide on the scientific terms.
- [ ] Delete the two `.ph` rules at the top of `phd-defense/index.html` (the draft highlights).

After the defense:

- [ ] Make the page public: put the text back into `phd-defense/index.html`, remove the lock, and delete `_scripts/encrypt_phd-defense.py`.
- [ ] Once the thesis is published, link to it instead of "full text to follow".
- [ ] Maybe add a PDF of the introduction, if copyright allows.

Publications page, once there are more papers:

- [ ] Put "Submitted and in preparation" above "Published".
- [ ] Maybe group the papers by year.
- [ ] Maybe a filter by topic.

Research page, when the postdoc starts:

- [ ] Rewrite the text around the postdoc.
- [ ] Add one figure per section.

Other ideas:

- [ ] A teaching and mentoring section or page, if applying for teaching positions.
- [ ] A page for other things (backpacking routes, ceramics): either here or nowhere.
- [ ] If the menu grows, a "More" item on phones.
