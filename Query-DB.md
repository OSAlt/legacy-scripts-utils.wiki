
Get list of all users that are proficient in language listed.

```sql
select c.user_id, c.email, c.discord, group_concat(lang.user_language)  from user_programming_languages as lang
join users as c on lang.user_id = c.user_id
where c.user_id in (select DISTINCT  user_id from user_programming_languages where user_language in ('HTML/JavaScript/CSS', 'Python'))
GROUP BY c.user_id, c.email, c.discord
```

Get list of all html developer with a high proficiency

```sql
select c.*, lang.description from user_programming_languages as lang
join users as c on lang.user_id = c.user_id
where user_language = 'HTML/JavaScript/CSS' and skillset > 3
ORDER BY lang.skillset desc; 
```
