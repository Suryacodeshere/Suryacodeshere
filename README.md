# Surya Kiran Gol

Full-stack developer working with TypeScript, React, Next.js, Node.js and PostgreSQL. I build real-time web apps and test what happens when requests compete or background jobs fail.

[Portfolio](https://suryakirangol.me) · [LinkedIn](https://www.linkedin.com/in/suryakirangol/) · [Email](mailto:suryakirangol7@gmail.com)

I’m studying Computer Science and Engineering at Brainware University (B.Tech, expected 2027). **Available to join immediately** for software engineering roles.

## Featured projects

### [TickrFlow](https://github.com/Suryacodeshere/TickrFlow) · [Try the demo](https://tickr-flow-nu.vercel.app/login)

Book adjacent seats, complete checkout and scan QR tickets. PostgreSQL row locks keep group reservations atomic. Redis Pub/Sub and Socket.IO distribute seat changes.

In each of [three local tests](https://github.com/Suryacodeshere/TickrFlow#reservation-latency), 50 accounts requested one seat concurrently. One request secured the hold and 49 received HTTP 409.

### [MailFlow](https://github.com/Suryacodeshere/MailFlow) · [Try the guest demo](https://mailflow-surya.vercel.app/demo)

Schedule personalized emails from a CSV and track delivery per recipient. PostgreSQL stores the schedule before BullMQ queues the jobs. A recovery task requeues overdue jobs, and workers flag uncertain deliveries for review.

### [AI Resume Builder](https://github.com/Suryacodeshere/ai-resume-builder) · [Open the editor](https://ai-resume-builder-tau-six.vercel.app)

Convert a PDF or text into editable sections with Gemini, preview changes in React and Redux, and export an A4 PDF.

[Tripzy](https://github.com/Suryacodeshere/Tripzy) is my earlier ride-sharing project with live location updates and Razorpay integration.

## Tools I use

- **Frontend** · React, Next.js, Redux, Tailwind CSS
- **Backend** · Node.js, Express, Socket.IO, BullMQ
- **Data** · PostgreSQL, Redis, MongoDB, Prisma, Mongoose
- **Testing and delivery** · Playwright, k6, Node.js test runner, Docker Compose, GitHub Actions
