# [The Oscar Award](https://www.kaggle.com/datasets/unanimad/the-oscar-award/data)
## Цей набір даних містить фрагмент бази даних «Оскар», де записані лауреати та номінанти на премію «Оскар» за період з 1927 по 2024 рік.
### В даному датасеті я вирішив проаналізувати декілька тенденцій:
**1. Хто є найуспішнішими режисерами усіх часів за кількістю отриманих Оскарів у цій категорії (топ-3)**
<pre>select name, count(ceremony) as wins_times
from sql-projects-430609.Sql_projects.OscarAwards
where category = 'DIRECTING' and winner is true
group by name
order by wins_times desc
limit 3</pre>

**2. Хто з акторів та акторок мав найбільше номінацій на Оскар, але досі не отримав жодного (топ-3)**
<pre>with winners as (select *
from sql-projects-430609.Sql_projects.OscarAwards
where category like 'ACT%' and winner is true)

select name,count(winner) as times
from sql-projects-430609.Sql_projects.OscarAwards
where name not in (select name from winners) and category like 'ACT%'
group by name
order by times desc
limit 3</pre>

**3. Хто найчастіше номінувався серед жінок та чоловіків в акторстві**
<pre>with actor as (select name, count(*) as actor_nominations
from sql-projects-430609.Sql_projects.OscarAwards
where category like 'ACTOR% '
group by name
order by actor_nominations desc
limit 1),

actress as (select name, count(*) as actress_nominations
from sql-projects-430609.Sql_projects.OscarAwards
where category like 'ACTRESS%'
group by name
order by actress_nominations desc
limit 1)

select * from actor
union all
select * from actress;</pre>

**4. Хто з акторів чи акторок найдовше чекав від першої номінації до отримання Оскара**
<pre>with first_nom as(select name, min(year_ceremony) as nom_year
from sql-projects-430609.Sql_projects.OscarAwards
where category like 'ACT%' and winner = false
group by name),

win as (select name, min(year_ceremony) as win_year
from sql-projects-430609.Sql_projects.OscarAwards
where category like 'ACT%' and winner = true
group by name)

select first_nom.name, win.win_year - first_nom.nom_year as period
from first_nom
inner join win on first_nom.name = win.name
order by period desc 
limit 1</pre>