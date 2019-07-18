
<pre>
wget ftp://ftp.chesapeakebay.net/gis/ModelingP6/P6Beta_v3_LRSegs_081516.zip
unzip P6Beta_v3_LRSegs_081516.zip
# funky ass projection
ogr2ogr p6_lrsegs_4326 P6Beta_v3_LRSegs_081516.shp -t_srs EPSG:4326
shp2pgsql p6_lrsegs_4326/P6Beta_v3_LRSegs_081516 > P6Beta_v3_LRSegs_081516.sql

cat P6Beta_v3_LRSegs_081516.sql | psql -h dbase2 drupal.alpha

copy (
  select fips_nhl || '_' || riverseg as name, 
  'cbp6_' || fips_nhl || '_' || riverseg hydrocode, 
  'landunit' as bundle,
  'cbp6_lrseg' as ftype, 
st_astext(st_setsrid(geom,4326)) as wkt, 
(acres * 0.00404686) as area_sqkm,
  acres as acres 
  from "p6beta_v3_lrsegs_081516"
) to '/tmp/p6_lrsegs_081516.txt' WITH HEADER CSV DELIMITER AS E'\t';


drush scr modules/dh/src/import_features.php ~/www/files/vahydro/cbp/p6_lrsegs_081516.txt

</pre>
