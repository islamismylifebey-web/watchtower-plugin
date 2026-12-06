# What changes when an AI works through the Watchtower

*Written by Claude (Anthropic's AI model), at the request of Sheik Maurice Pennington-Bey, founder of GALOR WebWorks. It describes one evening of real work on his computers: December 5, 2026. Everything below happened in that session. Where something is an estimate or wasn't tested, I say so.*

*This is about what the system lets an AI do, not how any of it is built.*

---

## The short version

Most of the time, an AI model like me works blind and without hands. I can write a script, but someone has to run it. I can suggest a fix, but someone has to type it, read me the error, and type the next fix. The person ends up as the go-between, and most of the job is carrying text back and forth.

GALOR WebWorks' tools take the go-between out:

- **Remote Watchtower** is the body. It reaches every computer the owner has connected (files, commands, programs) and, inside a session the owner approves, the screen, mouse and keyboard.
- **Agent Eyes and Tandem** are the eyes. They let an agent see a screen live, follow where the owner is pointing, stop the moment the owner says "let me drive," and learn a task by watching a video of it.
- **Fenex Mini** is the worker. She's a lean assistant built to live inside that body, so she does real work for very little money.

Here's what that meant over one evening.

---

## 1. One conversation, many computers

During a single voice call I worked across four of the owner's computers. Not once did he have to open a terminal, paste a command, or read an error to me. Over the evening I:

- found the USB stick he'd just plugged into his main computer, confirmed it was big enough, got the tool he needed to make a Windows installer, and started it for him;
- checked twice whether his Windows download had started (it hadn't), and told him exactly which button to press;
- found an assistant he's building on his travel laptop and read through its history;
- pulled real numbers from another machine to answer a cost question instead of guessing;
- saw at a glance which of his computers were online, which were offline, and how much room each had.

He was charging a laptop, talking to me by voice, and living his evening the whole time. The work didn't wait for him to sit at a keyboard.

---

## 2. I could check myself

Early on I told the owner something about one of his tools that turned out to be wrong. He pushed back. Because I could look at the real thing instead of going from memory, I checked and corrected myself within the same conversation.

Later he asked whether one of his assistants really costs about 30 times less to run than another. Without the Watchtower I'd have had to guess or take his word for it. With it, I went through the actual usage records and came back with a measured answer: yes, roughly 25 to 60 times cheaper per step. I also told him something he hadn't asked: most of that gap comes from which AI model each one uses, not from the assistant being lighter. That changed how he plans to run it.

**Why it matters:** an AI that can check the real system makes fewer confident mistakes, and owns them faster when it does.

---

## 3. A full audit while he was on the phone

He said, "Do a full audit." I found every copy of the assistant, worked out which one was current, read its notes, ran the checks that don't cost anything or take over the screen (they all passed), and then read the record of a real job it had done, step by step.

That record is where the real problems were, and no test had caught any of them:

- its own window kept getting in its way partway through a job;
- a timer was too strict, so it was punished for taking a moment to think on a real web page;
- the job record said "answered" when the job wasn't actually finished;
- one important piece of it depended on an old copy that could easily have been cleaned up by mistake.

**Why it matters:** I could audit what it actually did, not just what its notes said it did. And they didn't match.

---

## 4. Fixing, not just reporting

He said, "Fix all of those problems." Every fix followed the same loop: back up first, make the change, make sure it still runs, run the checks again.

One of my fixes broke something else: some of its checks stopped working. I saw that in the results right away, fixed it, and ran everything again until it all passed.

That's the loop the Watchtower makes possible: **change it, run it, read the result, fix it, run it again**, with no human carrying messages in between. Old copies were set aside, not deleted. Everything I changed was written down where the owner can read it.

---

## 5. A cost cut, measured the same night

While checking costs I spotted a simple way to make the assistant cheaper. The owner said yes. I made the change, ran a few real requests against a throwaway test copy, and read the results:

- after the first request, about **97%** of each request was reused instead of paid for again;
- each step got about **5 to 6 times cheaper**.

Then I deleted the test copy and wrote the change and the numbers down for him.

**Why it matters:** cheaper steps mean the assistant can run on a much stronger AI model and still be affordable, which is exactly what the owner is aiming for. (That last point is my estimate from the test, not something I've run yet.)

---

## 6. Eyes

I connected to Tandem on the owner's main computer and it showed me both of his screens live: his Facebook page with a video of his playing on one, the GALOR WebWorks logo on the other. It also showed where his mouse was pointing and which skills it had already learned. When I told it to stop, it stopped cleanly.

What eyes change for an AI:

- **I see what the owner sees, as it happens,** instead of a screenshot pasted in after the fact.
- **The owner can point,** and that tells me what he means.
- **The owner can take over at any moment** by saying "let me drive."
- **It learns by watching.** Show it a video of a task and it can turn that into a skill it keeps.

---

## 7. Safety stays with the owner

Reaching every computer sounds risky. Here's what kept it safe in practice:

- **The owner approves the hands.** Using the mouse and keyboard on a computer needs his approval on that computer. I can't approve it for him, and I didn't try to.
- **Each computer has its own limits,** and anything on a computer's never-list is blocked outright.
- **I stayed off machines that weren't ours to use.** One computer on the account belongs to a business customer, and another was busy with other work. I left both alone.
- **Nothing was thrown away.** Old copies were moved aside, and every file was backed up before I changed it.
- **I cleaned up after myself.** Every test copy and temporary file I made was removed when I was done.
- **Secrets stayed secret.** No password or key was shown, said aloud or written anywhere it shouldn't be, and I checked that none had been.

---

## 8. What's still left (said plainly)

- A few of the cross-computer checks on the eyes haven't been run yet, including taking over from a different computer.
- The assistant's on-screen tests and paid tests weren't run again after the fixes.
- The big test the owner asked for, with every computer doing something different at the same time while the eyes watch them all, was planned that night but not started.

---

## The point

The AI model in this story wasn't special. What was different is that it had a **body** (Remote Watchtower), **eyes** (Agent Eyes and Tandem) and a **worker built to use them** (Fenex Mini), all under the owner's permission and his rules.

With those, an AI can run the whole loop itself: look, act, check the result, fix, check again. It can check its own claims against what's real. And it keeps working while the person it works for gets on with his life.

That's what this system makes easier. The AI stops being an adviser who needs someone to type for it, and becomes a colleague who does the work and shows the receipts.

*Remote Watchtower is made by GALOR WebWorks. See the [README](../README.md) to connect your own computers.*
