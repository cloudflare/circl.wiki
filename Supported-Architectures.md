Generic Go code allows simpler implementations across different architectures. However, implementations specific for amd64 and arm64 can be adopted if improves the performance of the package.

Following table describes implementation status of generic code as well as platform specific.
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
	<tr>
		<td>/dh/x25519</td>
		<td colspan="3">Relies on /math/fp25519</td>
	</tr>
	<tr>
		<td>/dh/x448</td>
		<td colspan="3">Relies on /math/fp448</td>
	</tr>
	<tr>
		<td>/ecc/p384</td>
		<td>&nbsp;</td>
		<td>Yes</td>
		<td>Yes</td>
	</tr>	
	<tr>
		<td>/math/fp25519</td>
		<td>Yes</td>
		<td>Yes</td>
		<td>No</td>
	</tr> 
	<tr>
		<td>/math/fp448</td>
		<td>Yes</td>
		<td>Yes</td>
		<td>No</td>
	</tr> 
	<tr>
		<td>/sign/ed25519</td>
		<td colspan="3">Relies on /math/fp25519</td>
	</tr>
</table>
