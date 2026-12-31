**Patient Appointment Tracker API**

A REST API built with FastAPI, SQLAlchemy and SQLite to track patient appointments.

**Features**

- Create, view, update and delete patient appointment records
- Request validation with Pydantic
- Returns a 404 error when a record is not found

**Data fields**

Name, phone, doctor, appointment date and status

**Endpoints**

| Method	| Path | Action |
| --- | --- | ---|
|POST	| /patients	| Add a record |
|GET | /patients/	| List all records |
|GET |	/patients/{id} | View one record |
|PUT |	/patients/{id} | Update a record |
|DELETE | /patients/{id} | Delete a record |

**Run it**

`bash
git clone https://github.com/caroworkhub-cell/appointment_tracker_API.git`

`cd appointment_tracker_API`

`pip install -r requirements.txt`

`uvicorn main:app --reload``

Then open http://127.0.0.1:8000/docs to try the endpoints.

Uses mock data only.
