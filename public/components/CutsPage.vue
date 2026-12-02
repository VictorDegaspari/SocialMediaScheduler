<script setup>
import {onMounted, ref, useTemplateRef, watch} from 'vue';
import ConnectionIcon from './ConnectionIcon.js';
import CollectionPagination from './CollectionPagination.vue';
import CutImportButton from './CutImportButton.vue';
import CutJobCard from './CutJobCard.vue';
import CutsDependencies from './CutsDependencies.vue';
const props = defineProps(['jobs','dependencies','pagination','date','safeLink','createDisabled','view','importFile']);
const tabs = [
  {id: 'projects', label: 'Projetos', href: '#cuts'},
  {id: 'create', label: 'Criar novos cortes', href: '#cuts/new'},
];
const projects = useTemplateRef('projects');
const watermark = ref(null);
const watermarkPreviewVersion = ref(0);
const watermarkBusy = ref(false);
const watermarkError = ref('');
watch(() => props.view, view => {
  if (view === 'create') projects.value?.querySelectorAll('video').forEach(video => video.pause());
});

async function updateWatermark(method, file) {
  if (watermarkBusy.value) return;
  watermarkBusy.value = true;
  watermarkError.value = '';
  try {
    const headers = {'X-Watcher-Request': '1'};
    if (file) headers['Content-Type'] = file.type || 'application/octet-stream';
    const response = await fetch('/api/cuts/watermark', {method, headers, body: file});
    const result = await response.json();
    if (!response.ok) throw new Error(result.error || 'Não foi possível atualizar a marca-d’água.');
    watermark.value = result;
    if (result.enabled) watermarkPreviewVersion.value += 1;
  } catch (error) {
    watermarkError.value = error.message;
  } finally {
    watermarkBusy.value = false;
  }
}

onMounted(() => updateWatermark('GET'));

function chooseWatermark(event) {
  const file = event.target.files[0];
  event.target.value = '';
  if (file) void updateWatermark('PUT', file);
}

function navigateTabs(event) {
  const tab = event.currentTarget;
  const links = [...tab.parentElement.querySelectorAll('[role="tab"]')];
  let target;
  switch (event.key) {
    case 'ArrowLeft':
    case 'ArrowRight': target = links.find(link => link !== tab); break;
    case 'Home': target = links[0]; break;
    case 'End': target = links.at(-1); break;
    case ' ': target = tab; break;
    default: return;
  }
  event.preventDefault();
  target.focus({preventScroll: true});
  target.click();
}
</script>

<template>
  <div id="cuts-panel">
    <div class="page-head">
      <div>
        <span class="eyebrow">CORTES PARA VÍDEOS E SHORTS</span>
        <h1>Gerador de cortes</h1>
        <p class="subtitle">Acompanhe a geração e revise os cortes antes de postar.</p>
      </div>
      <div class="form-actions">
        <CutImportButton :import-file="importFile" />
        <button class="button" data-cuts-action="refresh">
          <ConnectionIcon name="refresh" />
          Atualizar
        </button>
      </div>
    </div>
    <div class="cuts-page-tabs" role="tablist" aria-label="Gerador de cortes">
      <a v-for="tab in tabs" :id="'cuts-tab-' + tab.id" :key="tab.id" :href="tab.href" role="tab"
        :aria-controls="'cuts-view-' + tab.id" :aria-selected="view === tab.id" :tabindex="view === tab.id ? 0 : -1"
        @keydown="navigateTabs">{{ tab.label }}</a>
    </div>
    <details class="panel cuts-create cuts-watermark-settings" @toggle="event => { if (event.target.open) updateWatermark('GET'); }">
      <summary>
        <span class="cuts-watermark-summary">
          <span>Marca-d’água padrão</span>
          <span v-if="watermark?.enabled" class="cuts-watermark-preview">
            <img :src="'/api/cuts/watermark/image?v=' + watermarkPreviewVersion"
              :style="{opacity: watermark.opacity}" alt="Prévia da marca-d’água">
          </span>
        </span>
      </summary>
      <p>Aplica a imagem aos novos cortes e aos MP4 importados. Você pode ajustar ou remover a marca em Elementos.</p>
      <p v-if="watermark" role="status">{{ watermark.enabled ? 'Marca-d’água ativada' : 'Sem marca-d’água padrão' }}</p>
      <div class="form-actions">
        <label for="cuts-default-watermark">Imagem da marca-d’água</label>
        <input id="cuts-default-watermark" type="file" accept="image/png,image/jpeg,image/webp"
          :disabled="watermarkBusy" @change="chooseWatermark">
        <button v-if="watermark?.enabled" type="button" class="button small" :disabled="watermarkBusy"
          @click="updateWatermark('DELETE')">Remover marca padrão</button>
      </div>
      <p v-if="watermarkError" role="alert">{{ watermarkError }}</p>
    </details>
    <div v-show="view === 'create'" id="cuts-view-create" class="cuts-intro" role="tabpanel" aria-labelledby="cuts-tab-create">
      <section class="panel cuts-create">
        <div class="connection-title">
          <div class="folder-icon">
            <ConnectionIcon name="youtube" />
          </div>
          <h2>Criar novos cortes</h2>
        </div>
        <form id="cuts-create-form">
          <div class="form-field">
            <label for="cuts-url">Link do vídeo no YouTube</label>
            <input id="cuts-url" name="url" type="url" required maxlength="2000" placeholder="https://www.youtube.com/watch?v=..." autocomplete="off">
            <small>Um vídeo por projeto. O áudio original é mantido.</small>
          </div>
          <div class="field-row">
            <div class="form-field">
              <label for="cuts-count">Quantidade de cortes</label>
              <select id="cuts-count" name="count">
                <template v-for="n in [1,2,3,4,5]">
                  <option :value="n" :selected="n===3">{{ n }} corte{{ n>1?'s':'' }}</option>
                </template>
              </select>
            </div>
            <div class="form-field">
              <label for="cuts-duration">Duração desejada</label>
              <select id="cuts-duration" name="targetSeconds">
                <template v-for="([v,t]) in [[30,'30 segundos'],[60,'60 segundos'],[90,'90 segundos'],[120,'2 minutos'],[180,'3 minutos']]">
                  <option :value="v" :selected="v===60">{{ t }}</option>
                </template>
              </select>
            </div>
          </div>
          <div class="form-field">
            <label for="cuts-language">Idioma falado no vídeo</label>
            <select id="cuts-language" name="language">
              <option value="pt">Português</option>
              <option value="auto">Detectar automaticamente</option>
              <option value="en">Inglês</option>
              <option value="es">Espanhol</option>
            </select>
          </div>
          <div class="form-actions">
            <button class="button primary" type="submit" :disabled="createDisabled">
              <ConnectionIcon name="play" />
              Gerar cortes
            </button>
            <button class="button" type="submit" data-cut-source-range :disabled="createDisabled">Escolher trecho</button>
          </div>
          <p class="tip">Em gravações longas, use Escolher trecho para baixar e analisar apenas o intervalo escolhido.</p>
        </form>
        <div id="cuts-dependencies">
          <CutsDependencies :dependencies="dependencies" />
        </div>
      </section>
      <aside class="cuts-guide">
        <span class="eyebrow">VOCÊ REVISA O RESULTADO</span>
        <h2>Da fala original à legenda.</h2>
        <p>O gerador transcreve o áudio, sugere trechos e prepara cortes para revisar. Em Ajustar, escolha Shorts vertical ou vídeo horizontal, com ou sem legendas.</p>
        <ol>
          <li>
            <strong>Assista à prévia.</strong>
            <span>Os trechos são sugestões automáticas baseadas na fala.</span>
          </li>
          <li>
            <strong>Ajuste o que precisar.</strong>
            <span>Corrija palavras, tempos, duração, formato e enquadramento.</span>
          </li>
          <li>
            <strong>Escolha o canal e poste.</strong>
            <span>O envio acontece depois da sua aprovação.</span>
          </li>
        </ol>
        <p class="cuts-review-note">A transcrição automática pode errar. Confira a legenda ouvindo o áudio antes de postar.</p>
        <p class="tip">Os arquivos são mantidos após postar. Use “Baixar MP4” para reutilizar no TikTok ou YouTube e exclua manualmente quando terminar. O histórico é preservado.</p>
      </aside>
    </div>
    <section v-show="view === 'projects'" id="cuts-view-projects" ref="projects" role="tabpanel" aria-labelledby="cuts-tab-projects">
      <div id="cuts-jobs">
        <template v-if="jobs.length">
          <CutJobCard v-for="job in jobs" :key="job.id" :job="job" :date="date" :safe-link="safeLink" />
        </template>
        <template v-else>
          <div class="panel empty-state cuts-empty">
            <h2>Nenhum projeto de cortes</h2>
            <p>Importe um MP4 para editar um corte pronto ou use Criar novos cortes para selecionar trechos de um vídeo do YouTube.</p>
          </div>
        </template>
      </div>
      <div id="cuts-pagination">
        <CollectionPagination :page="pagination" scope="cuts" />
      </div>
    </section>
  </div>
</template>
