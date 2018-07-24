import org.apache.spark.sql.types.{StructField, StructType, StringType, LongType}
import org.apache.spark.sql.types.Metadata

val myManualSchema = StructType(Array(StructField("DEST_COUNTRY_NAME", StringType, true), StructField("ORIGIN_COUNTRY_NAME", StringType, true), StructField("count", LongType, false) ))


val df =spark.read.format("csv").schema(myManualSchema).load("/FileStore/tables/2015_summary-ebaee.csv")


Problem Background
You are the data analyst at a large investment firm that is contemplating to invest in large
infrastructure projects in various parts of the world. Your task is to provide data driven advice to
the stakeholders, that will enable them to make a sound investment decisions. Failure to make
the best decision may result in large financial consequences and irreversible damage to the
company reputation and brand.

Your manager has instructed you to use the GDELT dataset, because the veracity of this data
has been established. You may useother datasets to support your analysis, however when you
do you must confirm the veracity of the data.

Compare six countries over the last 2-year period.Factors to compare
- Relationship with other countries
- Political climate
- Country security
- General public sentiment in the countries