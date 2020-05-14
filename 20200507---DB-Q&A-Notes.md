## Attendees:
* Joel Henderson
* John Ritchey
* Adam Kendis
* Jake Mensch
* John Darragh
* Cynthia Kiser
* Tim Eccleston

# Resources:
[Meeting Video Recording](https://drive.google.com/file/d/1cB_eymzPYKCIBOy7fEp1QEqBPji-4jA9/view?usp=sharing)  
[PG Performance Test](https://gist.github.com/joelparkerhenderson/c641d7cdf61c429d5d980b84ac0ddeea)  
[Postgres SQL Range Types](https://www.postgresql.org/docs/9.3/rangetypes.html)  
[Intro to materialized views:](https://spin.atomicobject.com/2018/04/09/postgres-materialized-views/)  
[PG Pass](https://www.postgresql.org/docs/9.4/libpq-pgpass.html)  
[Allows for Env File auto look at startup](https://direnv.net/)  

# Purpose(s) of the meeting:
* Background: 3 teams were looking for help with their postgres DB.  We reached out to CFA and got Tim and Joel (with H4LA) to advise our devs.
* 311 - Needs help improving DB performance to have much faster response times for user requests prior to beta release in time for meeting with the mayor.
* Food Oasis - Needs some help with postgres.  John has a lot of experience with DB Administration
* Civic Tech Index - Needs to setup a database for the project.

# Notes:


### PG Performance Test
Joel, using a typical MacBook, typical PG 12, and I generated a demo table and data. A few findings are below.
* No meaningful speed difference between using categories as text vs. categories as enum. I’m presuming that the categories are generally short words. Adding an index gave 4x speed.
* The PG time comparison functions are even slower than I thought. Adding an index to the timestamp column gave a 30x improvement.
* Pre-calculating a column “recent_week” and its index, as we discussed, was 10x /worse/ than just using the timestamp field and its index. EXPLAIN shows PG ignores the recent_week index, instead doing a full scan.