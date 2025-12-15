<script>
  import { parse } from 'svelte/compiler';
  import { parseYamlEvents, createICal } from './calendar.js';
  let fileName = '';
  let errorMessage = '';
  let dragOver = false;
  let isValidYaml = false;

  function downloadICal(calendar, filename) {
    const icalString = calendar.toString();
    const blob = new Blob([icalString], {
      type: 'text/calendar;charset=utf-8',
    });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = filename.replace(/\.(yaml|yml)$/, '.ics');
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
  }

  function processFile(file) {
    if (!file) return;

    // Check if file has .yaml or .yml extension
    const validExtensions = ['.yaml', '.yml'];
    const hasValidExtension = validExtensions.some((ext) =>
      file.name.toLowerCase().endsWith(ext)
    );

    if (!hasValidExtension) {
      fileName = '';
      errorMessage =
        'Invalid file type. Please upload a YAML file (.yaml or .yml)';
      isValidYaml = false;
      return;
    }

    fileName = file.name;
    errorMessage = '';
    isValidYaml = false;

    // get file content
    const reader = new FileReader();
    reader.onload = (e) => {
      try {
        const fileContents = e.target.result;
        const parsedData = parseYamlEvents(fileContents);
        const calendar = createICal(
          parsedData.name || 'Calendar',
          parsedData.events
        );
        isValidYaml = true;
        errorMessage = '';

        // Automatically download the iCal file
        downloadICal(calendar, fileName);
        console.log(parsedData);
      } catch (error) {
        console.error(error);
        errorMessage = `Error parsing YAML file: ${error.message}`;
        isValidYaml = false;
      }
    };
    reader.readAsText(file);
  }

  function handleFileSelect(event) {
    const file = event.target.files[0];
    processFile(file);
  }

  function handleDrop(event) {
    event.preventDefault();
    dragOver = false;
    const file = event.dataTransfer.files[0];
    processFile(file);
  }

  function handleDragOver(event) {
    event.preventDefault();
    dragOver = true;
  }

  function handleDragLeave() {
    dragOver = false;
  }

  function downloadTemplate() {
    const link = document.createElement('a');
    link.href = '/src/assets/demo.yaml';
    link.download = 'demo.yaml';
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
  }
</script>

<main class="container-fluid px-5 mt-5">
  <div class="row">
    <div class="col-12">
      <h1 class="text-center mb-4">ical Builder</h1>

      <div class="text-center mb-3">
        <p class="text-muted">
          Need a template? Download
          <button
            class="btn btn-link p-0"
            on:click={downloadTemplate}
            style="text-decoration: underline; vertical-align: baseline;"
          >
            a sample YAML file
          </button>
          to get started. Modify and reupload it to generate your iCal file.
        </p>
      </div>

      <div
        class="border rounded p-5 text-center"
        class:border-primary={dragOver}
        class:bg-light={dragOver}
        style="border-style: dashed !important; cursor: pointer;"
        on:drop={handleDrop}
        on:dragover={handleDragOver}
        on:dragleave={handleDragLeave}
        role="button"
        tabindex="0"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="48"
          height="48"
          fill="currentColor"
          class="bi bi-cloud-arrow-up mb-3 text-primary"
          viewBox="0 0 16 16"
        >
          <path
            fill-rule="evenodd"
            d="M7.646 5.146a.5.5 0 0 1 .708 0l2 2a.5.5 0 0 1-.708.708L8.5 6.707V10.5a.5.5 0 0 1-1 0V6.707L6.354 7.854a.5.5 0 1 1-.708-.708l2-2z"
          />
          <path
            d="M4.406 3.342A5.53 5.53 0 0 1 8 2c2.69 0 4.923 2 5.166 4.579C14.758 6.804 16 8.137 16 9.773 16 11.569 14.502 13 12.687 13H3.781C1.708 13 0 11.366 0 9.318c0-1.763 1.266-3.223 2.942-3.593.143-.863.698-1.723 1.464-2.383zm.653.757c-.757.653-1.153 1.44-1.153 2.056v.448l-.445.049C2.064 6.805 1 7.952 1 9.318 1 10.785 2.23 12 3.781 12h8.906C13.98 12 15 10.988 15 9.773c0-1.216-1.02-2.228-2.313-2.228h-.5v-.5C12.188 4.825 10.328 3 8 3a4.53 4.53 0 0 0-2.941 1.1z"
          />
        </svg>
        <h5>Drop your file here</h5>
        <p class="text-muted">or click to browse</p>
        <input
          type="file"
          class="form-control d-none"
          id="fileInput"
          on:change={handleFileSelect}
        />
        <label for="fileInput" class="btn btn-primary">Choose File</label>
      </div>

      {#if errorMessage}
        <div class="alert alert-danger mt-4" role="alert">
          <strong>Error:</strong>
          {errorMessage}
        </div>
      {:else if fileName && isValidYaml}
        <div class="alert alert-success mt-4" role="alert">
          <strong>File uploaded:</strong>
          {fileName}
        </div>
      {/if}
    </div>
  </div>
</main>
