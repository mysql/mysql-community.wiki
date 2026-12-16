[← Community Spotlight](Community-Spotlight)

### 1. How did you get started with MySQL, and what was the version you first used?

I started with MySQL in 2005, during my third year at university. We had a dedicated databases course, and after it we added a database to every course project we built. MySQL was the default choice for those projects. I still remember the exam for that course. It was a 40-question test, and I finished it faster than anyone else in the group, which surprised everyone in the room.

### 2. Who in the MySQL community has influenced you the most, and why?

Two people: Peter Zaitsev and Vadim Tkachenko, the founders of Percona. I work at Percona, but that is not the reason I name them. Peter is enthusiastic about everything he works on. After a conversation with him I come away recharged, with new ideas and the energy to try them. Vadim is the opposite kind of influence. He is steady as a rock, and his depth of knowledge shows me how much I still have to learn. After every conversation with him I want to study more, so that I can keep up with him the next time we talk.

### 3. What's one thing the MySQL community has taught you?

The MySQL community taught me that I am not alone. Whatever the problem is, there are people who are ready to help and suggest a solution. I also found good friends in this community.

### 4. Which MySQL community event or interaction has stayed with you, and why?

MySQL Belgian Days is my favorite community event. Every year I learn something new there and get a clear picture of what is happening across the MySQL ecosystem. It is also where I meet friends from the community.

### 5. What's your favorite MySQL feature that you think more people should know about?

My favorite is MySQL Shell, and I like it enough to contribute to it. Many people still use the classic `mysql` client and never try Shell. It works in SQL, JavaScript and Python modes, so you can script admin tasks in a real programming language. It also has parallel dump and load utilities and an upgrade checker that make daily DBA work easier.

### 6. If you could add one thing to the MySQL ecosystem tomorrow, what would it be?

Analytics and vector search would be obvious choices, but work on both is in progress. I would pick security instead, starting with SBOMs (software bills of materials) for every MySQL release. Users should be able to check a release's dependencies easily and confirm that the software they run is secure. This matters more in the AI era, when new CVEs appear every hour rather than every day.

### 7. What is one thing about MySQL you wish more people understood?

MySQL is still alive. You can read a lot about its decline, but it is still one of the most popular databases in the world. I hope that with help from the community it will take first place in the database rankings.

### 8. What's something about you that people in the MySQL community might be surprised to learn?

Outside my work at Percona, I teach DevOps at Chernihiv Polytechnic National University, so some future MySQL engineers are my students today. I have also finished my PhD research, and the defense is the only step left. And I co-founded a charitable organization that supports Ukrainians.

### 9. What's the most interesting MySQL problem you've had to solve?

Many years ago, as a beginner, I worked as a support engineer at a VoIP company. I got a task to upgrade MySQL on a customer's server, and the disk was completely full. To free up space, I looked for the holes that deleted rows leave inside the tables and rebuilt those tables to reclaim the space. Because the disk was full, I had to start with small tables to get enough room to rebuild the large ones. The customer allowed maintenance only for a few hours at night, so the whole job took me three months. After that, the upgrade went through.

### 10. What technology other than MySQL are you excited about right now?

Valkey. After the Redis license change, the community forked the project, kept it open source, and kept improving it. Today no single company controls Valkey, and anyone can contribute and influence where it goes. It reminds me of what the MySQL community does at its best.
