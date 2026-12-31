# MIR Study

Aplicación estática personal para preparar el MIR. Todo el contenido de la interfaz está en español; no incluye el material protegido.

## Publicación con GitHub Pages (português)

1. Entre em https://github.com/new e crie um repositório chamado `mir-study`. Pode ser público, pois a pasta deste repositório contém **somente o código da aplicação**. Não envie o banco JSON privado nem o PDF.
2. Extraia o ZIP. Na página de seu repositório, use **Add file → Upload files** e envie `index.html` (obrigatório), `README.md` e `.nojekyll` (opcional). Confirme o commit.
3. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main`, diretório `/ (root)`, e clique em **Save**. Aguarde a publicação.
4. Abra o endereço informado pelo GitHub Pages: normalmente `https://SEU-USUARIO.github.io/mir-study/`.
5. No site, vá a **Mis datos → Banco de preguntas → Seleccionar archivo** e importe o arquivo separado `mir-2016-2025.json`. Opcionalmente, anexe o seu PDF original em **PDF de referencia**.
6. Em **Cronograma**, escolha a data objetivo, dias de estudo e meta diária.

O GitHub Pages hospeda a interface, não os dados pessoais. O arquivo JSON, o PDF e o progresso persistem no navegador (IndexedDB e localStorage), não no repositório. Para usar outro navegador/dispositivo, faça novamente a importação do banco e transfira o progresso por **Mis datos → Exportar progreso/Importar progreso**. Limpar o armazenamento do site apaga os dados locais. Não publique nem compartilhe o material privado sem autorização.

## Estudio

- Banco con búsqueda de texto completo, asignatura, tema, año y estado.
- Sesión de estudio con corrección y comentario del documento tras comprobar la respuesta.
- Simulacros configurables, corrección al finalizar y puntuación neta orientativa.
- Cronograma de estudio flexible, cuaderno de errores, favoritos, notas, flashcards y estadísticas.
- Atajos en estudio: teclas 1–4 para seleccionar una opción, Enter para comprobar.
- El archivo privado se ha extraído automáticamente del documento proporcionado. Se recomienda consultar el PDF original al encontrar una pregunta con imágenes, tablas, símbolos o anomalías de formato. Las preguntas marcadas A se tratan como anuladas/impugnables según el libro y no se puntúan; una pregunta de tres alternativas se marca para revisión. No es una actualización clínica del material original.

## Local

También se puede abrir `index.html` en un navegador moderno. Si el almacenamiento de archivos locales está restringido por el navegador, sirve la carpeta con un servidor estático local o utiliza GitHub Pages.
