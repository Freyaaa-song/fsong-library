<template>
  <div class="container mt-5">
    <div class="row">
      <div class="col-md-8 offset-md-2">
        <h2 class="text-center mb-3">User Information Form</h2>

        <form @submit.prevent="submitForm" novalidate>
          <div class="row mb-3">
            <div class="col-md-6 col-sm-6">
              <label for="username" class="form-label">Username</label>
              <input
                type="text"
                id="username"
                class="form-control"
                v-model="formData.username"
                @blur="() => validateName(true)"
                @input="() => validateName(false)"
                :class="{ 'is-invalid': !!errors.username }"
              />
              <div v-if="errors.username" class="invalid-feedback">{{ errors.username }}</div>
            </div>

            <div class="col-md-6 col-sm-6">
              <label for="password" class="form-label">Password</label>
              <input
                type="password"
                id="password"
                class="form-control"
                v-model="formData.password"
                @blur="() => validatePassword(true)"
                @input="() => validatePassword(false)"
                :class="{ 'is-invalid': !!errors.password }"
              />
              <div v-if="errors.password" class="invalid-feedback">{{ errors.password }}</div>
            </div>
          </div>

          <!-- Resident + Gender in one line -->
          <div class="row mb-3">
            <div class="col-md-6 col-sm-6 d-flex align-items-center">
              <div class="form-check">
                <input
                  type="checkbox"
                  id="isAustralian"
                  class="form-check-input"
                  v-model="formData.isAustralian"
                  @change="() => validateResident(true)"
                  :class="{ 'is-invalid': !!errors.resident }"
                />
                <label class="form-check-label" for="isAustralian">Australian Resident?</label>
                <div v-if="errors.resident" class="invalid-feedback d-block">
                  {{ errors.resident }}
                </div>
              </div>
            </div>

            <div class="col-md-6 col-sm-6">
              <label for="gender" class="form-label">Gender</label>
              <select
                id="gender"
                class="form-select"
                v-model="formData.gender"
                @blur="() => validateGender(true)"
                @change="() => validateGender(false)"
                :class="{ 'is-invalid': !!errors.gender }"
              >
                <option value="">Select</option>
                <option value="male">Male</option>
                <option value="female">Female</option>
                <option value="other">Other</option>
              </select>
              <div v-if="errors.gender" class="invalid-feedback">{{ errors.gender }}</div>
            </div>
          </div>

          <div class="mb-3">
            <label for="reason" class="form-label">Reason for joining</label>
            <textarea
              id="reason"
              rows="3"
              class="form-control"
              v-model="formData.reason"
              @blur="() => validateReason(true)"
              @input="() => validateReason(false)"
              :class="{ 'is-invalid': !!errors.reason }"
            ></textarea>
            <div v-if="errors.reason" class="invalid-feedback">{{ errors.reason }}</div>
          </div>

          <!-- Centered buttons on one line -->
          <div class="d-flex justify-content-center gap-2">
            <button type="submit" class="btn btn-primary">Submit</button>
            <button type="button" class="btn btn-secondary" @click="clearForm">Clear</button>
          </div>
        </form>
        <div class="mt-5" v-if="submittedCards.length">
          <DataTable
            :value="submittedCards"
            paginator
            :rows="5"
            :rowsPerPageOptions="[5, 10, 20]"
            removableSort
            showGridlines
            responsiveLayout="scroll"
          >
            <Column field="username" header="Username" sortable />
            <Column header="Password">
              <template #body="{ data }">{{ maskedPwd(data.password) }}</template>
            </Column>
            <Column header="Australian Resident?" sortable>
              <template #body="{ data }">{{ residentText(data) }}</template>
            </Column>
            <Column field="gender" header="Gender" sortable />
            <Column field="reason" header="Reason" style="min-width: 18rem" />
          </DataTable>
        </div>

        <!-- Submitted cards -->

        <!-- <div class="row mt-5" v-if="submittedCards.length">
          <div class="d-flex flex-wrap justify-content-start">
            <div
              v-for="(card, index) in submittedCards"
              :key="index"
              class="card m-2"
              style="width: 18rem"
            >
              <div class="card-header">User Information</div>
              <ul class="list-group list-group-flush">
                <li class="list-group-item">Username: {{ card.username }}</li>
                <li class="list-group-item">Password: {{ card.password }}</li>
                <li class="list-group-item">
                  Australian Resident: {{ card.isAustralian ? 'Yes' : 'No' }}
                </li>
                <li class="list-group-item">Gender: {{ card.gender }}</li>
                <li class="list-group-item">Reason: {{ card.reason }}</li>
              </ul>
            </div>
          </div>
        </div> -->
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import DataTable from 'primevue/datatable'
import Column from 'primevue/column'

const formData = ref({
  username: '',
  password: '',
  isAustralian: false,
  reason: '',
  gender: '',
})

const submittedCards = ref([])

const errors = ref({
  username: null,
  password: null,
  resident: null,
  gender: null,
  reason: null,
})

/* Username: ≥ 3 chars */
const validateName = (blur) => {
  const v = formData.value.username.trim()
  if (v.length < 3) {
    if (blur) errors.value.username = 'Name must be at least 3 characters'
  } else {
    errors.value.username = null
  }
}

/* Password: ≥ 8, upper, lower, digit, special */
const validatePassword = (blur) => {
  const password = formData.value.password || ''
  const minLength = 8
  const hasUppercase = /[A-Z]/.test(password)
  const hasLowercase = /[a-z]/.test(password)
  const hasNumber = /\d/.test(password)
  const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(password)

  let msg = null
  if (password.length < minLength) msg = 'Password must be at least 8 characters'
  else if (!hasUppercase) msg = 'Include at least one uppercase letter'
  else if (!hasLowercase) msg = 'Include at least one lowercase letter'
  else if (!hasNumber) msg = 'Include at least one number'
  else if (!hasSpecialChar) msg = 'Include at least one special character'

  if (msg) {
    if (blur) errors.value.password = msg
  } else {
    errors.value.password = null
  }
}

/* Resident: must be checked */
const validateResident = (blur) => {
  if (!formData.value.isAustralian) {
    if (blur) errors.value.resident = 'Please confirm residency'
  } else {
    errors.value.resident = null
  }
}

/* Gender: must choose a value */
const validateGender = (blur) => {
  if (!formData.value.gender) {
    if (blur) errors.value.gender = 'Please select a gender'
  } else {
    errors.value.gender = null
  }
}

/* Reason: 10–200 chars */
const validateReason = (blur) => {
  const v = formData.value.reason.trim()
  if (v.length < 10 || v.length > 200) {
    if (blur) errors.value.reason = 'Reason must be 10–200 characters'
  } else {
    errors.value.reason = null
  }
}

const validateAll = () => {
  validateName(true)
  validatePassword(true)
  validateResident(true)
  validateGender(true)
  validateReason(true)
  return Object.values(errors.value).every((e) => !e)
}

const submitForm = () => {
  if (!validateAll()) return
  submittedCards.value.push({ ...formData.value })
  clearForm()
}

const clearForm = () => {
  formData.value = {
    username: '',
    password: '',
    isAustralian: false,
    reason: '',
    gender: '',
  }
  errors.value = {
    username: null,
    password: null,
    resident: null,
    gender: null,
    reason: null,
  }
}
const residentText = (row) => (row.isAustralian ? 'Yes' : 'No')
const maskedPwd = (pwd) => '•'.repeat(Math.max(4, (pwd || '').length))
</script>

<style scoped>
.card {
  border: 1px solid #ccc;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
.card-header {
  background-color: #275fda;
  color: white;
  padding: 10px;
  border-radius: 10px 10px 0 0;
}
.list-group-item {
  padding: 10px;
}
</style>
