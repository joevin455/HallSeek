# HallSeek

**Your exam hall, one tap away.**

HallSeek is a smart exam hall finder built for the RSET Students App. It keeps each student's hall details locked until the official 30-minute release time, then instantly shows their hall, floor and seat along with a 2D campus map and a route from the main entrance. No more crowding at notice boards or searching long lists.

> HallSeek does not change the college's 30-minute rule. It makes sure no student wastes those 30 minutes.

**Live demo: https://hallseek.ai.studio/
**Team:** Nexus Four 

---

## The problem

At RSET, students receive a dummy number on the hall ticket, but the real exam hall is released only 30 minutes before the exam. Hundreds of students then crowd the notice boards, scan long dummy-number lists and search for the hall, which wastes the window and causes stress and late arrivals.

## The solution

1. The student logs in with a college email and sees the hall ticket with the dummy number.
2. The exam cell uploads the allotment sheet in advance. It is validated and stays locked.
3. At the scheduled release time, the hall, floor and seat go live automatically.
4. The student taps **View Map** to see the hall highlighted with a route from the entrance.

## Features

**Student**
- Hall ticket with dummy number
- Locked status with a live countdown before release
- Hall, floor and seat shown after release, with "Released at" and "Updated at" times
- Interactive 2D floor plan with the assigned hall highlighted and a route from the main entrance
- Allotment cached on the device so it still opens offline once loaded

**Exam cell (admin)**
- CSV upload of the allotment sheet
- Validation report for duplicate dummy numbers, missing fields and unknown halls
- Preview table, scheduled release time and a "Publish now" option for demos
- Edit a single allotment after release (students see the "Updated at" time change)
- Downloadable sample CSV

**Reliability**
- Friendly messages for wrong login, invalid file or no data yet
- Loading states and a mobile-first layout (works at 360 px width)

## Demo logins

| Role | Email | Notes |
|------|-------|-------|
| Student | `student@rset.edu.in` | Dummy number `4821` |
| Exam cell admin | `examcell@rset.edu.in` | Upload and publish allotments |

> Only `@rset.edu.in` emails are accepted. All data in this prototype is synthetic.

## Try it in 2 minutes

1. Open the live demo and log in as **Exam cell admin**.
2. Click **Download sample CSV** (or use `sample_allotment.csv` from this repo) and upload it.
3. Check the validation result, set a release time (or click **Publish now**).
4. Log out and log in as **Student** (dummy number 4821).
5. Open the **Exam Hall** tile, then tap **View Map**.

## CSV format

| Column | Description |
|--------|-------------|
| `dummy_no` | Student's dummy number (must be unique) |
| `block` | Building name |
| `hall` | Hall name, e.g. `LH-1` |
| `floor` | Floor number |
| `row` | Row in the hall |
| `seat` | Seat number |

A ready-to-use file is included: [`sample_allotment.csv`](sample_allotment.csv)

```csv
dummy_no,block,hall,floor,row,seat
4821,Main Building,LH-1,1,3,17
4822,Main Building,LH-1,1,3,18
4823,Main Building,LH-2,1,1,5
```

## Tech stack

- Web app (HTML, CSS, JavaScript / React)
- SVG floor plans for the 2D map
- Browser storage for offline caching
- Hosted on Google AI Studio

## Run locally

```bash
git clone https://github.com/<your-username>/hallseek.git
cd hallseek
npm install
npm run dev
```

Then open the address shown in the terminal (usually http://localhost:5173).

## Future scope

- 3D / AR navigation and seat-level view
- Multiple blocks and floors with stair routing
- SMS fallback for students without internet
- Reuse of the map for fest and Friday activity venues

## Project status

Prototype built for the RSET ideathon. All student data is synthetic.
