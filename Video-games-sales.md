# Video games sales
## Цей набір даних містить список відеоігор, продажі яких перевищили 100 000 копій.
### В даному датасеті я вирішив проаналізувати деілька тенденцій:
**1.Регіональні продажі.**
select genre,Sum(Global_Sales),
Round((NullIf(sum(NA_Sales),0)*100/sum(Global_Sales)),2) || '%' as NA_sl,
Round((NullIf(sum(EU_Sales),0)*100/sum(Global_Sales)),2) || '%' as EU_sl,
Round((NullIf(sum(JP_Sales),0)*100/sum(Global_Sales)),2) || '%' as JP_sl,
Round((NullIf(sum(Other_Sales),0)*100/sum(Global_Sales)),2) || '%' as Other_sl, 
from sql-projects-430609.Sql_projects.VgSales
group by genre
order by Sum(Global_Sales) desc

**2.Продажі унікальних відеоігор.**
with uniq_games as (select distinct name as uniq_name
from sql-projects-430609.Sql_projects.VgSales)
select distinct uniq_name, b.global_sales
from uniq_games
left join sql-projects-430609.Sql_projects.VgSales as b
on uniq_games.uniq_name = b.name
order by b.global_sales desc

**3. Загальні продажі за платформами.**
select platform, sum(Global_Sales) as Global_sl
from sql-projects-430609.Sql_projects.VgSales
group by platform
order by Global_sl desc

**4. Загальні продажі за жанрами.**
select genre, sum(Global_Sales) as Global_sl
from sql-projects-430609.Sql_projects.VgSales
group by genre
order by Global_sl desc

**5.Продажі по роках.**
select year, sum(Global_Sales) as Global_sl
from sql-projects-430609.Sql_projects.VgSales
group by year
order by Global_sl desc
