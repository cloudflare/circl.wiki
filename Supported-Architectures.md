Generic Go code allows simpler implementations across different architectures. However, implementations specific for amd64 and arm64 can be adopted if improves the performance of the package.

Following table describes implementation status of

<table>
	<tr>
		<th>package</th>
		<th>generic code</th>
		<th>amd64</th>
		<th>arm64</th>
	</tr>
	<tr>
		<td>/dh/fourQ</td>
		<td>No</td>
		<td>Yes</td>
		<td>No</td>
	</tr>
	<tr>
		<td>/dh/sidh</td>
		<td>Yes</td>
		<td>Yes</td>
		<td>Yes</td>
	</tr>
	<tr>
		<td>/dh/sike</td>
		<td>Yes</td>
		<td>Yes</td>
		<td>Yes</td>
	</tr>

</table>