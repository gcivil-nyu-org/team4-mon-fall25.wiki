# CineMatch — Group Room Flow

## Who’s Who

* **User**: the person using CineMatch right now.
* **App**: the CineMatch client (mobile/web).
* **Room**: the group room/session service.
* **Friends**: other members already in the room.
* **Movie Engine**: recommendation/matching backend.

## Join Room

* User opens CineMatch and **joins a group room** via code/QR.
* App **connects the user** to the Room service.
* Room **notifies Friends** that a new member has joined (so UIs can refresh presence/roster).

## Get Movies to Vote On

* App **asks Movie Engine** for a **batch of 10 movie cards**.
* Movie Engine **returns 10 cards** (titles, posters, metadata).

## Vote Loop (Per Card)

* For each card, the **User taps Like/Dislike** in the App.
* *(Implicit)* App **stores the vote** locally and/or **queues it for sync**.

## Share & Sync Votes

* App **sends the user’s votes** to the Room.
* Room **syncs votes with Friends** (broadcasts everyone’s latest choices in real time).
* Room **requests a match check** from the Movie Engine (compute common likes across members).

## Consensus Branch

* **If consensus is found** (e.g., everyone liked the same title or threshold met):

  * Movie Engine **returns the agreed movie** to Room.
  * Room **notifies all Friends**.
  * Friends’ apps (including the User’s) **display the common movie**.
* **Else (no consensus yet)**:

  * Movie Engine **supplies the next batch of 10 cards**.
  * App **prompts the User to continue voting**, and the cycle repeats.

[![Group watcher epic — preview](https://github.com/user-attachments/assets/dc29c2f1-3d4d-4931-8c53-df718e363458)](https://www.mermaidchart.com/app/projects/f3d492e7-04dc-4ee0-92f6-93169d2c3040/diagrams/3f46c1e3-6b13-4b21-9bca-f16c0309fdfb/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiM2Y0NmMxZTMtNmIxMy00YjIxLTliY2EtZjE2YzAzMDlmZGZiIiwiYWNjZXNzIjoiRWRpdCIsImlhdCI6MTc2MDM3ODA5Mn0.Ljz0Op-mAGR82L05bougUSIMk-GY9vXtf-03LW_Qgt4)
# CineMatch — Community Matching Flow (Solo Mode)

## Who’s Who

* **Solo User**: the person using CineMatch alone.
* **App**: the CineMatch client (mobile/web).
* **Community**: the pool of other users participating in discovery.
* **Movie Engine**: the backend that serves recommendations.
* **Peer**: another user who can be matched with the Solo User.

## Step-by-Step Flow

* **Open CineMatch**

  * Solo User → App: Open the app.

* **Join Community**

  * Solo User → App: Join the community and choose genres.

* **Start Recommendations**

  * App → Movie Engine: Start movie recommendations.
  * Movie Engine → Solo User: Show movie cards.

* **Rate Movies (Loop)**

  * Loop: For each card, Solo User → App: Like / Dislike.

* **Compare with Others**

  * App → Community: Compare the Solo User’s likes with other users.

## Match Branch

* **If 20+ Matches Found**

  * Community → App: Match with another user.
  * App → Solo User: Show **“Super Match”** with **Peer**.
  * App → Peer: Notify match with **Solo User**.

* **Else (No Strong Match)**

  * App → Solo User: Keep recommending movies.
[![Solo community watching — preview](https://github.com/user-attachments/assets/e3569fe2-785d-4d1e-8b64-159046abfb3b)](https://www.mermaidchart.com/app/projects/f3d492e7-04dc-4ee0-92f6-93169d2c3040/diagrams/c77c1a03-0205-40bc-aaf0-aa74328a8f1b/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiYzc3YzFhMDMtMDIwNS00MGJjLWFhZjAtYWE3NDMyOGE4ZjFiIiwiYWNjZXNzIjoiVmlldyIsImlhdCI6MTc2MDM3ODIxNn0.u3dlL6m2tT-h1rL36rUMoPdbDDnaCiijhqO1apd4yUI)


