<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { CompanyService, type ApiCompany } from '@/services/companyService'

const route = useRoute()
const router = useRouter()
const company = ref<ApiCompany | null>(null)
const loading = ref(true)

onMounted(async () => {
  const companyId = route.params.id as string

  try {
    company.value = await CompanyService.getCompanyById(companyId)
    loading.value = false
  } catch (error) {
    console.error('Erro ao carregar empresa:', error)
    loading.value = false
  }
})

const goBack = () => {
  router.push('/empresas')
}
</script>

<template>
  <main class="screen">
    <section class="content" aria-label="Detalhes da Empresa">
      <div v-if="loading" class="loading">
        <div class="spinner"></div>
        <p>Carregando detalhes da empresa...</p>
      </div>

      <div v-else-if="!company" class="error">
        <h2>Empresa não encontrada</h2>
        <p>A empresa solicitada não foi encontrada.</p>
      </div>

      <div v-else class="company-details-wrapper">
        <div class="company-details">
          <div class="company-header">
            <div class="company-main-content">
              <button @click="goBack" class="back-button-absolute" aria-label="Voltar para lista de empresas">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M19 12H5M12 19l-7-7 7-7" />
                </svg>
              </button>
              <div class="title-row">
                <h1 class="company-name">{{ company.name }}</h1>
              </div>
              <div class="company-info">
                <div class="info-item">
                  <strong>Localização:</strong> Prédio {{ company.building }}<template v-if="company.floor">, {{ company.floor }} andar</template>
                </div>

                <div class="info-item">
                  <strong>Descrição:</strong>
                  <span class="description-text">{{ company.description }}</span>
                </div>

                <div class="info-item" v-if="company.services?.length">
                  <strong>Serviços:</strong>
                  <div class="services-list">
                    <span v-for="service in company.services" :key="service" class="service-tag">
                      {{ service }}
                    </span>
                  </div>
                </div>

                <div class="info-item" v-if="company.fullDescription">
                  <strong>Descrição Completa:</strong> {{ company.fullDescription }}
                </div>
              </div>
            </div>
            <div class="company-logo">
              <div class="placeholder-img">IMG</div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.screen {
  height: 100dvh;
  overflow: hidden;
}

.content {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  overflow: hidden;
  gap: 1rem;
  padding: 3rem 1.25rem 1rem;
}

.company-details-wrapper {
  background: #f5f5f8;
  width: 100vw;
  margin-left: calc(-50vw + 50%);
  padding: 2.5rem 0;
}

.company-details {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  max-width: 950px;
  margin: 0 auto;
  width: 85%;
  padding: 0 1.25rem;
  overflow: visible;
}


.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  padding: 3rem;
  color: #6b7280;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #f3f4f6;
  border-top: 3px solid #d4af37;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.error {
  text-align: center;
  padding: 3rem;
  color: #6b7280;
}

.error h2 {
  color: #374151;
  margin-bottom: 0.5rem;
}



.company-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
  gap: 1rem;
}

.company-main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 2.5rem;
  min-height: 300px;
  position: relative;
  overflow: visible;
}

.title-row {
  display: flex;
  align-items: center;
}

.company-name {
  font-size: 2.8rem;
  font-weight: 700;
  color: #d4af37;
  line-height: 1.3;
  margin: 0;
  word-wrap: break-word;
  hyphens: auto;
  flex: 1;
}

.back-button-absolute {
  position: absolute;
  left: -150px;
  top: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  border: none;
  color: black;
  cursor: pointer;
  padding: 0.75rem;
  border-radius: 12px;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  z-index: 10;
}

.back-button-absolute:hover {
  background-color: #f5f5f5;
  color: black;
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.back-button-absolute svg {
  width: 24px;
  height: 24px;
}

.back-button {
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  border: none;
  color: black;
  cursor: pointer;
  padding: 0.75rem;
  border-radius: 12px;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  flex-shrink: 0;
}

.back-button:hover {
  background-color: #f5f5f5;
  color: black;
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.back-button svg {
  width: 24px;
  height: 24px;
}

.company-logo {
  width: 160px;
  height: 280px;
  flex-shrink: 0;
}

.placeholder-img {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #d9d9df, #c4c4c9);
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  color: #4b5563;
  font-size: 1.5rem;
  letter-spacing: 0.5px;
}

.company-info {
  display: flex;
  flex-direction: column;
  gap: 2.0rem;
  max-width: 650px;
}

.info-item {
  font-size: 1.1rem;
  line-height: 1.5;
  color: #374151;
}

.info-item strong {
  color: #111827;
  font-weight: 700;
}

.description-text {
  display: block;
  margin-top: 0.25rem;
}

.services-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 0.5rem;
}

.service-tag {
  background: #d4af37;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
  white-space: nowrap;
  box-shadow: 0 2px 4px rgba(212, 175, 55, 0.2);
}

@media (max-width: 768px) {
  .company-header {
    flex-direction: column;
    gap: 1rem;
    text-align: left;
  }

  .title-row {
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .company-logo {
    width: 150px;
    height: 200px;
    align-self: center;
  }

  .company-name {
    font-size: 2.5rem;
    text-align: center;
  }

  .company-main-content {
    text-align: center;
  }

  .company-details {
    width: 95%;
    padding: 0 1rem;
  }
}
</style>
