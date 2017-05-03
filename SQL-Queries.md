select * from regionperiodcombinedsummary
where regiontype = 'MPFCOMBINEDMKT'
and regioncode= '1922'
and period between '200703' and '201703'
and groupingclass = 'MarketRank'
order by groupinglevel, period

the table above is for niche level data at the market, submarket, zip levels.

When you want US, you have to bump to the regions level table which is:

select * from regionperiodregionalcombinedsummary
where regiontype = 'COREUS NONYC'
and regioncode = 'US PRIMARYSECONDARY'
and period between '200703' and '201703'
and groupingclass = 'MarketRank'
