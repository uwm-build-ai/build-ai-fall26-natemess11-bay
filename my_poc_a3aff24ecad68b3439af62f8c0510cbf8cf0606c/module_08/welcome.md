# 👋 Welcome to my app

```sql
SELECT * FROM projects WHERE id = 'move_club'
```
{: .query bind="projects" #my_project }

**{= my_project.first.name }** — {= my_project.first.story }

I chose this project because physical activity is extremely important but finding the time can be hard. I want to help people find the time and energy to workout. 

My aim: social impact and money.

My twist: quick with notifications to keep user's ready for their workout. Also motivational quotes. 