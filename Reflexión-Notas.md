Cache: The same one-word change to app.py took 2.29 s in one Dockerfile order and 8.31 s in the other. In your own words, why did that happen? 
Then think about your team’s Java project: what would take the place of pip install there, and what would it cost you if its layer was rebuilt on every code change?

Shared state: All five replicas answered with different hostnames, but the counter went 8, 9, 10 without resetting. Where does that number actually live? What would have happened to the counter if it had been stored inside each web container instead?

Risk: Traefik was given docker.sock, and your app container runs as app instead of root. For each one, what is the risk being managed, and why is it fine for this workshop but not for production?

---
After down the row survived, but after down -v it was gone. Where did the data live in each case, and what would have happened if db had no volume?

Image B shows Mounted from jasubsastre/friendlyhello for most layers. What does that tell you about how layers are identified and shared?

The final proyecto image has only the JRE and the .jar and runs as app. What risks would remain if you had shipped the Maven stage as the final image, or run as root?