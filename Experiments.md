For a full list of experiments we have run on the contributed data, please see https://wiki.mozilla.org/Context_Graph/Experiment_Summary

This page lists some simple experiments, in the form of SQL statements run against the database without any additional code or logic.

## Top 20 Domains by Cumulative Session Count

    select u.hostname, count(s.id)
    from sessions s inner join urls u on s.url_id = u.id
    group by u.hostname
    order by count(s.id) desc limit 20;

## Top 20 Domains by Cumulative Session Duration

    select u.hostname, sum(s.duration)
    from sessions s inner join urls u on s.url_id = u.id
    group by u.hostname
    order by sum(s.duration) desc limit 20;

## Top 20 URLs by Unique Users

    select substr(u.url, 0, 70) as url, count(distinct s.user_id) as num
    from sessions s inner join urls u on s.url_id = u.id
    group by u.url having count(distinct s.user_id) > 50
    order by num desc limit 20;

## Top 20 Domains by Unique Users

    select u.hostname as hostname, count(distinct s.user_id) as num
    from sessions s inner join urls u on s.url_id = u.id
    group by u.hostname having count(distinct s.user_id) > 100
    order by num desc limit 20;

## User Sign-ups per Day

    select date(created), count(*)
    from users where created > '2016-09-19'
    group by date(created)
    order by date(created);

## Sessions per Day

    select date(start_time), count(*)
    from sessions
    group by date(start_time)
    order by date(start_time) asc;

## Total Counts

    select count(*) from users;
    select count(*) from urls;
    select count(*) from sessions;
    select count(distinct hostname) from urls;

## Check for URLs with [USERNAME] token

    select url from urls where url like '%[USERNAME]%';
