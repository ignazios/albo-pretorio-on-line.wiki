<table class="albo_cell" border="1">
<tbody>
	<tr>
		<th scope="row"><label>Endpoint per le Categorie</label></th>
		<td>_Url sito_/wp-json/alboonline/v1/categorie</td>
	</tr>
	<tr>
		<th scope="row"><label>Endpoint per gli Enti</label></th>
		<td>_Url sito_/wp-json/alboonline/v1/enti</td>
	</tr>
	<tr>
		<th scope="row"><label>Endpoint per il singolo Atto</label></th>
		<td>
<table class="noalbo_cell">
<tbody><tr>
	<td>_Url sito_/wp-json/alboonline/v1/atto/Numero_atto/Anno_Atto</td>
	</tr>
	<tr>
	<td><em>es. http://albo.eduva.org/wp-json/alboonline/v1/atto/1/2018  verranno restituiti i dati dell'atto n. 1 del 2018</em></td>
	</tr>
</tbody></table>
				</td>
			</tr>
			<tr>
				<th scope="row">
					<label>Endpoint per gli Atti</label>
				</th>
				<td>
					<table class="noalbo_cell" border="1">
						<tbody><tr>
							<td colspan="3">
				_Url sito_/wp-json/alboonline/v1/atti?parametro1=valore1&amp;parametro2=valore2 ...
							</td>
						</tr>
						<tr>
							<td colspan="3">
				<em>es. http://albo.eduva.org/wp-json/alboonline/v1/atti?stato=1  verranno restituiti i dati di tutti gli atti correnti</em>
							</td>
						</tr>
						<tr>
							<th>Parametro</th>
							<th>Valore di Default</th>
							<th>Valori ammissibili</th>
						</tr>
						<tr>
							<td>stato</td>
							<td>1</td>
							<td>Numero 1 (atti correnti) o 2 (atti storico)</td>
						</tr>
						<tr>
							<td>per_page</td>
							<td>10</td>
							<td>Numero atti per pagina &gt; 0</td>
						</tr>						
						<tr>
							<td>page</td>
							<td>1</td>
							<td>Numero pagina &gt; 0</td>
						</tr>						
						<tr>
							<td>categorie</td>
							<td>0 (Nessun filtro sulle categorie)</td>
							<td>Elenco ID delle Categorie codificate separate da , es. 1,5,9</td>
						</tr>						
						<tr>
							<td>ente</td>
							<td>-1 ente principale</td>
							<td>Ente degli atti</td>
						</tr>						
						<tr>
							<td>numero</td>
							<td>0 (Nessun filtro sul numero)</td>
							<td>Numero atto</td>
						</tr>						
						<tr>
							<td>anno</td>
							<td>0 (Nessun filtro sull'anno)</td>
							<td>Anno atto</td>
						</tr>						
						<tr>
							<td>oggetto</td>
							<td>'' (Nessun filtro sull'oggetto)</td>
							<td>Oggetto atto</td>
						</tr>						
						<tr>
							<td>riferimento</td>
							<td>'' (Nessun filtro sul riferimento)</td>
							<td>Riferimento atti</td>
						</tr>						
						<tr>
							<td>dadata</td>
							<td>0 (Nessun filtro sulla data di inizio)</td>
							<td>Data inizio intervallo di filtro in formato gg/mm/aaaa</td>
						</tr>						
						<tr>
							<td>adata</td>
							<td>0 (Nessun filtro sulla data di fine)</td>
							<td>Data fine intervallo di filtro in formato gg/mm/aaaa</td>
						</tr>	
					</tbody></table>
			</td></tr>
		  </tbody></table>