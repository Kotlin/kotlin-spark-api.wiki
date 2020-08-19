# Types

<table>
<tr>
<td> FilteringIterator </td>
<td> <code>class FilteringIterator<T : Any?> (source: Iterator<T>,predicate: (T) -> Boolean) : AbstractIterator</code> </td>
</tr>
<tr>
<td> KSparkSession </td>
<td> 
This wrapper over SparkSession which provides several additional methods to create <code>org.apache.spark.sql.Dataset</code>.

<code>inline class KSparkSession(spark: SparkSession)</code> </td>
</tr>
<tr>
<td> SparkSession </td>
<td> <code>typealias SparkSession = org.apache.spark.sql.SparkSession</code> </td>
</tr>
</table>

# Functions

<table>
<tr>
<td> <code>&&</code> </td>
<td> <code>infix fun Column.&&(c: Column): Column</code> </td>
</tr>
<tr>
<td> <code>==</code> </td>
<td> <code>infix fun Column.==(c: Column): Column</code> </td>
</tr>
<tr>
<td> as </td>
<td> <code>inline fun <R : Any?> Dataset<*>.as(): Dataset<R></code> </td>
</tr>
<tr>
<td> debug </td>
<td> A utility to simplify calling <code>Dataset.debug</code> from Kotlin.

<code>fun <T : Any?> Dataset<T>.debug(): Dataset<T></code> </td>
</tr>
<tr>
<td> debugCodegen </td>
<td> A utility to simplify calling <code>Dataset.debugCodegen</code> from Kotlin.

<code>fun <T : Any?> Dataset<T>.debugCodegen(): Dataset<T> </code> </td>
</tr>
<tr>
<td> downcast </td>
<td> <code>inline fun <T : Any?, R : Any?> Dataset<T>.downcast(): Dataset<R> </code> </td>
</tr>

<tr>
<td> dsOf </td>
<td> A utility method to create a Dataset from list.

<code>inline fun <T : Any?> SparkSession.dsOf(vararg t: Array<Out T>): Dataset<T> </code> </td>
</tr>
<tr>
<td> encoder </td>
<td> Main method of API, which gives you seamless integraion with Spark: It creates encoder for any given supported type TSupported types are data classes, primitives, and Lists, Maps and Arrays containing them.

<code>inline fun <T : Any?> encoder(): Encoder<T> </code> </td>
</tr>
<tr>
<td> eq </td>
<td> <code>fun Column.eq(c: Column): Column</code> </td>
</tr>
<tr>
<td> filter </td>
<td> <code>fun <T : Any?> Iterator<T>.filter(func: (T) -> Boolean): Iterator<T></code> </td>
</tr>
<tr>
<td> filterNotNull </td>
<td> <code>fun <T : Any?> Dataset<T>.filterNotNull(): Dataset<T></code> </td>
</tr>
<tr>
<td> flatMap </td>
<td> <code>inline fun <T : Any?, R : Any?> Dataset<T>.flatMap(noinline func: (T) -> Iterator<R>): Dataset<R></code> </td>
</tr>
<tr>
<td> flatten </td>
<td> <code>inline fun <T : Any?, I : Iterable<T>> Dataset<I>.flatten(): Dataset<T></code> </td>
</tr>
<tr>
<td> forEach </td>
<td> <code>inline fun <T : Any?> Dataset<T>.forEach(noinline func: (T) -> Unit)</code> </td>
</tr>
<tr>
<td> fullJoin </td>
<td> Alias for Dataset.joinWith which passes "full" argument and respects the fact that in result of join any element of resulting tuple is nullable.

<code>inline fun <L : Any?, R : Any?> Dataset<L>.fullJoin(right: Dataset<R>, col: Column): Dataset<Pair<L??, R??>></code> </td>
</tr>
<tr>
<td> generateEncoder </td>
<td> <code>fun <T : Any?> generateEncoder(type: KType, cls: KClass<*>): Encoder<T></code> </td>
</tr>
<tr>
<td> groupByKey </td>
<td> <code>inline fun <T : Any?, R : Any?> Dataset<T>.groupByKey(noinline func: (T) -> R): KeyValueGroupedDataset<R, T></code> </td>
</tr>
<tr>
<td> innerJoin </td>
<td> Alias for Dataset.joinWith which passes "inner" argument.

<code>inline fun <L : Any?, R : Any?> Dataset<L>.innerJoin(right: Dataset<R>, col: Column): Dataset<Pair<L, R>></code> </td>
</tr>
<tr>
<td> leftJoin </td>
<td> Alias for Dataset.joinWith which passes "left" argument and respects the fact that in result of left join right relation is nullable.

<code>inline fun <L : Any?, R : Any?> Dataset<L>.leftJoin(right: Dataset<R>, col: Column): Dataset<Pair<L, R??>></code> </td>
</tr>
<tr>
<td> lit </td>
<td> <code>fun lit(a: Any): Column</code> </td>
</tr>
<tr>
<td> map </td>
<td> <code>inline fun <T : Any?, R : Any?> Dataset<T>.map(noinline func: (T) -> R): Dataset<R></code> 

<code>fun <T : Any?, R : Any?> Iterator<T>.map(func: (T) -> R): Iterator<R></code> </td>
</tr>
<tr>
<td> mapGroups </td>
<td> <code>inline fun <KEY : Any?, VALUE : Any?, R : Any?> KeyValueGroupedDataset<KEY, VALUE>.mapGroups(noinline func: (KEY, Iterator<VALUE>) -> R): Dataset<R></code> </td>
</tr>
<tr>
<td> mapPartitions </td>
<td> <code>inline fun <T : Any?, R : Any?> Dataset<T>.mapPartitions(noinline func: (Iterator<T>) -> Iterator<R>): Dataset<R></code> </td>
</tr>
<tr>
<td> mapValues </td>
<td> <code>inline fun <KEY : Any?, VALUE : Any?, R : Any?> KeyValueGroupedDataset<KEY, VALUE>.mapValues(noinline func: (VALUE) -> R): KeyValueGroupedDataset<KEY, R></code> </td>
</tr>
<tr>
<td> partition </td>
<td> <code>fun <T : Any?> Iterator<T>.partition(size: Int): Iterator<List<T>></code> </td>
</tr>
<tr>
<td> reduceGroups </td>
<td> <code>inline fun <KEY : Any?, VALUE : Any?> KeyValueGroupedDataset<KEY, VALUE>.reduceGroups(noinline func: (VALUE, VALUE) -> VALUE): Dataset<Pair<KEY, VALUE>></code> </td>
</tr>
<tr>
<td> rightJoin </td>
<td> Alias for Dataset.joinWith which passes "right" argument and respects the fact that in result of right join left relation is nullable.

 <code>inline fun <L : Any?, R : Any?> Dataset<L>.rightJoin(right: Dataset<R>, col: Column): Dataset<Pair<L??, R>></code> </td>
</tr>
<tr>
<td> schema </td>
<td> <code>fun schema(type: KType, map: Map<String, KType>): DataType</code> </td>
</tr>
<tr>
<td> setLogLevel </td>
<td> <code>fun SparkContext.setLogLevel(level: SparkLogLevel)</code> </td>
</tr>
<tr>
<td> showDS </td>
<td> Alternative to <code>Dataset.show</code> which returns source dataset. Useful for debug purposes when you need to view content of dataset as intermediate operation.

<code>fun <T : Any?> Dataset<T>.showDS(numRows: Int, truncate: Boolean): Dataset<T></code> </td>
</tr>
<tr>
<td> sort </td>
<td> Alias for Dataset.sort which forces user to provide sortedcolumns from source dataset.

<code>inline fun <T : Any?> Dataset<T>.sort(columns: (Dataset<T>) -> Array<Column>): Dataset<T></code> </td>
</tr>
<tr>
<td> to </td>
<td> <code>inline fun <R : Any?> Dataset<*>.to(): Dataset<R></code> </td>
</tr>
<tr>
<td> toArray </td>
<td> <code>inline fun <R : Any?> Dataset<*>.toArray(): Array<R></code> </td>
</tr>
<tr>
<td> toDS </td>
<td> Utility method to create dataset from list.

<code>inline fun <T : Any?> SparkSession.toDS(list: List<T>): Dataset<T></code>
<code>inline fun <T : Any?> List<T>.toDS(spark: SparkSession): Dataset<T></code>
 </td>
</tr>
<tr>
<td> toList </td>
<td> <code>inline fun <T : Any?> Dataset<Row>.toList(): MutableList<T></code>
 </td>
</tr>
<tr>
<td> withCached </td>
<td> 
This function creates block, where one can call any further computations on already cached dataset. Data will be unpersisted automatically at the end of computation it may be useful in many situations, for example when one needs to write data to several targets.

<code>ds.withCached {
  write()
     .also { it.orc("First destination") }
     .also { it.avro("Second destination") }
}
</code>

<code>inline fun <T : Any?, R : Any?> Dataset<T>.withCached(blockingUnpersist: Boolean, executeOnCached: Dataset<T>.() -> R): R</code>
 </td>
</tr>
<tr>
<td> withSpark </td>
<td> Wrapper for spark creation which allows to set different spark params.

<code>@JvmOverloads()
inline fun withSpark(props: Map<String, Any>, master: String, appName: String, logLevel: SparkLogLevel, func: KSparkSession.() -> Unit)</code>

<code>@JvmOverloads()
inline fun withSpark(builder: SparkSession.Builder, logLevel: SparkLogLevel, func: KSparkSession.() -> Unit)</code>

 </td>
</tr>
</table>

# Properties

<table>
<tr>
<td> ENCODERS </td>
<td> <code>@JvmField()
val ENCODERS: Map<KClass<*>, Encoder<*>></code> </td>
</tr>

<tr>
<td> sparkContext </td>
<td> <code>val SparkSession.sparkContext: SparkContext</code> </td>
</tr>

</table>
