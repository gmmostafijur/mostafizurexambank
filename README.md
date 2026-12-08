# Mostafizur Rahman Private Exam — mostafizurexambank

SSC MCQ exam app for students. Students enter their name, pick a group,
subject and exam, and take the exam with a timer. Results and previous-exam
history (with charts) are saved per student.

## Deploy on Vercel

1. In Vercel, **Add New → Project → Import** this repository.
2. It is a static site — no framework, no build command, no environment
   variables needed. Output directory is the repository root.
3. The site will be live at `mostafizurexambank.vercel.app`.

## Supabase (optional, for online result history)

1. Run `supabase-setup.sql` in the Supabase Dashboard SQL Editor of the
   project used for the exam app.
2. In `index.html`, fill in `SUPABASE_CONFIG` at the top of the script with
   that project's URL and **anon (publishable)** key. Never use the
   service_role key in the app.
3. Until Supabase is configured, results are saved on the student's own
   device (localStorage) and previous-exam history works per device.

## Admin

The start screen has an অ্যাডমিন section (default password `admin123`,
changeable inside the panel) to create new exams from question photos
(OCR) or typed questions.

## প্রশ্নে ছবি ও টেবিল যোগ করা

A question can carry these optional fields (they work in built-in exams,
admin-created exams, and exported/imported exam JSON):

- `img` — image URL shown under the question text. A relative path
  (`images/q1.png` — put the file in the repo's `images/` folder),
  a full URL, or a data-URL. Tap the image to view it full-size.
- `imgAlt` — alt text for the image (optional).
- `table` — array of rows; the first row is the header. Rendered as a
  real table above the options.
- `oImg` — array parallel to the options (`o`); an image URL for one
  option, e.g. `[null, "images/opt-b.png", null, null]`.
- A stimulus (উদ্দীপক) can also carry `img` / `imgAlt` / `table`.

Example:

```json
{
  "q": "নিচের টেবিলটি দেখে উত্তর দাও — হিসাব-নিকাশের কাজে কোন সফটওয়্যারটি ব্যবহার করা হয়?",
  "table": [["সফটওয়্যার", "কাজ"], ["MS Word", "লেখালেখি"], ["MS Excel", "হিসাব-নিকাশ"]],
  "o": ["MS Word", "MS Excel", "MS PowerPoint", "Notepad"],
  "a": 1,
  "e": "টেবিলে দেখা যাচ্ছে MS Excel হিসাব-নিকাশের কাজে ব্যবহার করা হয়।"
}
```

In the admin panel, each question card has a "ছবির লিংক" field for `img`.
Images and tables also appear on the result/review sheet (উত্তর পর্যালোচনা).

A sample exam — নমুনা পরীক্ষা — ছবি ও টেবিল (ICT, Class 9, Ch. 4, 2 questions,
5 minutes) — is included so students can see how image/table questions look.
