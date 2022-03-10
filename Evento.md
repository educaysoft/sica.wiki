Este modulo permite registra todos los eventos que se dan en el area académica, los cuales tiene un duración determinada.
Los eventos pasan por las siguiente etapa
1. Crado
2. Inscripcion
3. En ejecuciön
4. Suspendida
5. Culminada

Todo los eventos tiene un documento adjunto que correponde al modelo de certificado

La estructura de la tabla es 
idevento int.
titulo varchar(200).
fechacreacion date.
fechainicia datetime.
fechafinaliza datetime.
detalle text.
idevento_estado int.
idinstitucion int.
iddocumento int.
