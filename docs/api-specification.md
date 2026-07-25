# API Specification


Base URL:

/api/v1


---

# Matches


GET

/api/v1/matches


Returns upcoming matches.


---

# Players


GET

/api/v1/players/{id}


Returns player information.


---

# Predictions


POST

/api/v1/predictions


Input:

match_id


Output:


{
 probability,
 confidence,
 explanation
}


---

# Authentication

Protected endpoints require authentication.