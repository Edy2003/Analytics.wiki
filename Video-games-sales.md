# [Video games sales](https://www.kaggle.com/datasets/ulrikthygepedersen/video-games-sales)
## Цей набір даних містить список відеоігор, продажі яких перевищили 100 000 копій.
### В даному датасеті я вирішив проаналізувати декілька тенденцій:
**1.Регіональні продажі.**
<pre>select genre,Sum(Global_Sales),
Round((NullIf(sum(NA_Sales),0)*100/sum(Global_Sales)),2) || '%' as NA_sl,
Round((NullIf(sum(EU_Sales),0)*100/sum(Global_Sales)),2) || '%' as EU_sl,
Round((NullIf(sum(JP_Sales),0)*100/sum(Global_Sales)),2) || '%' as JP_sl,
Round((NullIf(sum(Other_Sales),0)*100/sum(Global_Sales)),2) || '%' as Other_sl, 
from sql-projects-430609.Sql_projects.VgSales
group by genre
order by Sum(Global_Sales) desc</pre>

**2.Продажі унікальних відеоігор.**
<pre>with uniq_games as (select distinct name as uniq_name
from sql-projects-430609.Sql_projects.VgSales)
select distinct uniq_name, b.global_sales
from uniq_games
left join sql-projects-430609.Sql_projects.VgSales as b
on uniq_games.uniq_name = b.name
order by b.global_sales desc</pre>

**3. Загальні продажі за платформами.**
<pre>select platform, sum(Global_Sales) as Global_sl
from sql-projects-430609.Sql_projects.VgSales
group by platform
order by Global_sl desc</pre>

**4. Загальні продажі за жанрами.**
<pre>select genre, sum(Global_Sales) as Global_sl
from sql-projects-430609.Sql_projects.VgSales
group by genre
order by Global_sl desc</pre>

**5.Продажі по роках.**
<pre>select year, sum(Global_Sales) as Global_sl
from sql-projects-430609.Sql_projects.VgSales
group by year
order by Global_sl desc</pre>

### Візуалізації
![image](https://github.com/user-attachments/assets/8d34f8c8-76e4-4a7e-b88d-b14cec338f24)
З даної візуалізації ми бачимо, що найпопулярнішим жанром ігор є екшин. А найпопулярнішою грою стала Wii Sports. Популярність ігор та жанрів визначалась за її глобальними продажами.

![image](https://github.com/user-attachments/assets/1f827c1f-dfd6-43fe-a55c-8d4aa1a2b8f2)
Найпопулярніші роки визначались за глобальними продажами, і в результаті досліджень видно, що найприбутковішим роком був 2008. Це зумовлено виходом нових світових блокбастерів, а саме: 
1. Grand Theft Auto IV
2. Mario Kart Wii
3. Super Smash Bros. Brawl
Також на цей період ігрові платформи набирають своєї пікової популярності

![image](https://github.com/user-attachments/assets/b7807cfd-5260-4ce1-a1ae-2ed80b20da5c)

У даній візуалізації зображено топ 10 платформ за регіональними продажами. З неї ми бачимо, що:
1. PS3 є найпопулярнішою
2. X3650 є найпопулярнішим у Північній Америці
3. В Європі одинаково користуються попитом як PS3 так і PS2

