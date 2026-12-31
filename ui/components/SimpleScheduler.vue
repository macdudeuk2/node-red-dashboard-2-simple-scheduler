<template>
  <div class="simple-scheduler">
    <div class="scheduler-header">
      <h3>{{ nodeName }}</h3>
      <button @click="openAddDialog" class="btn-add">+ Add schedule</button>
    </div>

    <div v-if="!loaded" class="loading-state">
      <p>Loading…</p>
    </div>

    <div v-else-if="schedules.length === 0" class="empty-state">
      <p>No schedules configured yet</p>
    </div>

    <div v-else class="schedule-list">
      <div v-for="schedule in schedules" :key="schedule.id" class="schedule-row">
        <div class="schedule-info">
          <div class="schedule-name">{{ schedule.name }}</div>
          <div class="schedule-timing">{{ formatTiming(schedule) }}</div>
          <div class="schedule-status" :class="{ active: isStatusActive(schedule) }">
            <i class="status-dot" :class="{ on: isStatusActive(schedule) }"></i>
            {{ formatStatus(schedule) }}
          </div>
        </div>

        <div class="schedule-actions">
          <button
            v-if="schedule.type === 'duration'"
            @click="triggerSchedule(schedule.id)"
            :disabled="!schedule.enabled"
            class="btn-play"
            :title="schedule.enabled ? 'Trigger now' : 'Enable schedule to trigger'"
            :aria-label="schedule.enabled ? 'Trigger now' : 'Enable schedule to trigger'"
          >
            <span class="play-icon" aria-hidden="true"></span>
          </button>

          <button
            type="button"
            class="toggle-switch"
            :class="{ on: schedule.enabled }"
            :aria-pressed="schedule.enabled ? 'true' : 'false'"
            :title="schedule.enabled ? 'Disable schedule' : 'Enable schedule'"
            @click="toggleSchedule(schedule.id)"
          >
            <span class="toggle-knob"></span>
          </button>

          <div class="menu-container">
            <button
              @click="toggleMenu(schedule.id, $event)"
              class="btn-menu"
              title="More actions"
              aria-label="More actions"
            >
              ⋮
            </button>
          </div>
        </div>
      </div>
    </div>

    <Teleport to="body">
      <div v-if="showAddDialog" class="ss-dialog-overlay" @mousedown.self="closeDialog">
        <div class="ss-dialog">
          <div class="ss-dialog-header">
            <h3>{{ editingSchedule ? 'Edit schedule' : 'Add schedule' }}</h3>
            <button @click="closeDialog" class="ss-dialog-close" title="Close">×</button>
          </div>

          <div class="ss-dialog-body">
            <div class="ss-field">
              <label>Name</label>
              <input
                v-model="formData.name"
                type="text"
                placeholder="Schedule name"
              />
            </div>

            <div class="ss-field">
              <label>Type</label>
              <select v-model="formData.type" @change="onTypeChange">
                <option value="daily">Daily</option>
                <option value="weekly">Weekly</option>
                <option value="once">One-time</option>
                <option value="timespan">Timespan</option>
                <option value="duration">Duration</option>
              </select>
            </div>

            <div v-if="formData.type === 'once'" class="ss-field">
              <label>Date and time</label>
              <input
                v-model="formData.date"
                type="datetime-local"
              />
            </div>

            <div v-if="formData.type === 'daily'" class="ss-field">
              <label>Time</label>
              <input
                v-model="formData.time"
                type="time"
              />
            </div>

            <div v-if="formData.type === 'weekly'">
              <div class="ss-field">
                <label>Days</label>
                <div class="ss-days">
                  <label v-for="day in daysOfWeek" :key="day.value" class="ss-day">
                    <input
                      type="checkbox"
                      :value="day.value"
                      v-model="formData.days"
                    />
                    {{ day.short }}
                  </label>
                </div>
              </div>
              <div class="ss-two">
                <div class="ss-field">
                  <label>On at</label>
                  <input v-model="formData.startTime" type="time" />
                </div>
                <div class="ss-field">
                  <label>Off at</label>
                  <input v-model="formData.endTime" type="time" />
                </div>
              </div>
            </div>

            <div v-if="formData.type === 'timespan'" class="ss-two">
              <div class="ss-field">
                <label>On at</label>
                <input v-model="formData.startTime" type="time" />
              </div>
              <div class="ss-field">
                <label>Off at</label>
                <input v-model="formData.endTime" type="time" />
              </div>
            </div>

            <div v-if="formData.type === 'duration'" class="ss-field">
              <label>Duration (minutes)</label>
              <input
                v-model.number="formData.durationMinutes"
                type="number"
                min="1"
              />
            </div>

            <button type="button" class="ss-advanced-toggle" @click="showAdvanced = !showAdvanced">
              Advanced
              <span>{{ showAdvanced ? '▴' : '▾' }}</span>
            </button>

            <div v-if="showAdvanced" class="ss-advanced">
              <div class="ss-field">
                <label>{{ needsOffPayload ? 'On payload' : 'Payload' }}</label>
                <div class="ss-payload">
                  <select v-model="formData.payloadOnType">
                    <option v-for="type in payloadTypes" :key="type.value" :value="type.value">
                      {{ type.label }}
                    </option>
                  </select>
                  <input
                    v-model="formData.payloadOn"
                    type="text"
                    :placeholder="getPayloadPlaceholder(formData.payloadOnType)"
                  />
                </div>
              </div>

              <div v-if="needsOffPayload" class="ss-field">
                <label>Off payload</label>
                <div class="ss-payload">
                  <select v-model="formData.payloadOffType">
                    <option v-for="type in payloadTypes" :key="type.value" :value="type.value">
                      {{ type.label }}
                    </option>
                  </select>
                  <input
                    v-model="formData.payloadOff"
                    type="text"
                    :placeholder="getPayloadPlaceholder(formData.payloadOffType)"
                  />
                </div>
              </div>

              <label class="ss-enable">
                <input type="checkbox" v-model="formData.enabled" />
                Enable schedule
              </label>
            </div>
          </div>

          <div class="ss-dialog-footer">
            <button @click="closeDialog" class="ss-btn">Cancel</button>
            <button @click="saveSchedule" class="ss-btn ss-btn-save">Save</button>
          </div>
        </div>
      </div>
    </Teleport>

    <Teleport to="body">
      <div
        v-if="openMenuId && menuPosition"
        class="ss-menu"
        :style="{ top: menuPosition.top + 'px', left: menuPosition.left + 'px' }"
      >
        <button
          v-for="schedule in schedules.filter(s => s.id === openMenuId)"
          :key="'edit-' + schedule.id"
          @click="editSchedule(schedule)"
          class="ss-menu-item"
        >
          Edit
        </button>
        <button
          v-for="schedule in schedules.filter(s => s.id === openMenuId)"
          :key="'copy-' + schedule.id"
          @click="copySchedule(schedule)"
          class="ss-menu-item"
        >
          Copy
        </button>
        <button
          @click="deleteSchedule(openMenuId)"
          class="ss-menu-item ss-menu-delete"
        >
          Delete
        </button>
      </div>
    </Teleport>
  </div>
</template>

<script>
const DAY_ORDER = ['monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday']
const DAY_SHORT = {
  monday: 'Mon',
  tuesday: 'Tue',
  wednesday: 'Wed',
  thursday: 'Thu',
  friday: 'Fri',
  saturday: 'Sat',
  sunday: 'Sun'
}
const WEEKDAY_INDEX = {
  Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6
}

export default {
  name: 'SimpleScheduler',
  inject: {
    $socket: { default: null },
    $dataTracker: { default: null }
  },
  props: {
    id: {
      type: String,
      required: true
    },
    props: {
      type: Object,
      default: () => ({})
    },
    state: {
      type: Object,
      default: () => ({})
    }
  },
  computed: {
    socket () {
      return this.$socket
    },
    nodeName () {
      return (this.props && this.props.name) || 'Schedules'
    },
    timezone () {
      return this.scheduleTimezone || (this.props && this.props.timezone) || Intl.DateTimeFormat().resolvedOptions().timeZone
    },
    needsOffPayload () {
      return this.formData.type === 'timespan' || this.formData.type === 'duration' || this.formData.type === 'weekly'
    }
  },
  data () {
    return {
      schedules: [],
      loaded: false,
      scheduleTimezone: null,
      nowTick: Date.now(),
      showAddDialog: false,
      showAdvanced: false,
      editingSchedule: null,
      formData: this.emptyForm(),
      payloadTypes: [
        { value: 'str', label: 'string' },
        { value: 'num', label: 'number' },
        { value: 'bool', label: 'boolean' },
        { value: 'json', label: 'JSON' }
      ],
      daysOfWeek: [
        { value: 'monday', short: 'Mon' },
        { value: 'tuesday', short: 'Tue' },
        { value: 'wednesday', short: 'Wed' },
        { value: 'thursday', short: 'Thu' },
        { value: 'friday', short: 'Fri' },
        { value: 'saturday', short: 'Sat' },
        { value: 'sunday', short: 'Sun' }
      ],
      openMenuId: null,
      menuPosition: null
    }
  },
  created () {
    if (typeof this.$dataTracker === 'function') {
      this.$dataTracker(this.id, this.onMsgInput, this.onWidgetLoad)
    }
    this.applyState(this.state)
  },
  mounted () {
    if (this.socket) {
      this.socket.on('msg-input:' + this.id, this.onMsgInput)
      this.socket.on('widget-load:' + this.id, this.onSocketLoad)
      this.socket.on('connect', this.onSocketConnect)
      this.socket.emit('widget-load', this.id)
    }

    this.requestSchedules()
    this._retryTimers = [400, 1500, 4000].map(delay => setTimeout(() => {
      if (!this.loaded) {
        this.requestSchedules()
        if (this.socket) this.socket.emit('widget-load', this.id)
      }
    }, delay))

    this._statusTimer = setInterval(() => {
      this.nowTick = Date.now()
    }, 15000)

    document.addEventListener('click', this.handleClickOutside)
  },
  beforeUnmount () {
    document.removeEventListener('click', this.handleClickOutside)
    if (this._retryTimers) {
      this._retryTimers.forEach(t => clearTimeout(t))
    }
    if (this._statusTimer) {
      clearInterval(this._statusTimer)
    }
    if (this.socket) {
      this.socket.off('msg-input:' + this.id, this.onMsgInput)
      this.socket.off('widget-load:' + this.id, this.onSocketLoad)
      this.socket.off('connect', this.onSocketConnect)
    }
  },
  methods: {
    emptyForm () {
      return {
        id: null,
        name: '',
        type: 'timespan',
        date: null,
        time: '09:00',
        days: [],
        startTime: '09:00',
        endTime: '17:00',
        durationMinutes: 60,
        payloadOn: 'true',
        payloadOnType: 'bool',
        payloadOff: 'false',
        payloadOffType: 'bool',
        enabled: true
      }
    },
    applySchedules (schedules, timezone) {
      if (!Array.isArray(schedules)) return
      this.schedules = schedules
      if (timezone) this.scheduleTimezone = timezone
      this.loaded = true
    },
    applyState (state) {
      if (state && state.schedulesReady && Array.isArray(state.schedules)) {
        this.applySchedules(state.schedules, state.timezone)
      }
    },
    onWidgetLoad (msg) {
      this.onMsgInput(msg)
    },
    onSocketLoad (msg, state) {
      this.applyState(state)
      this.onMsgInput(msg)
    },
    onSocketConnect () {
      this.requestSchedules()
      if (this.socket) this.socket.emit('widget-load', this.id)
    },
    onMsgInput (msg) {
      if (!msg) return
      if (msg.ui_update && Array.isArray(msg.ui_update.schedules)) {
        this.applySchedules(msg.ui_update.schedules, msg.ui_update.timezone)
      }
      if (msg.payload && msg.payload.command === 'schedules-updated') {
        this.applySchedules(msg.payload.schedules || [], msg.payload.timezone)
      }
    },
    requestSchedules () {
      if (this.socket) {
        this.socket.emit('widget-action', this.id, {
          action: 'list',
          payload: null
        })
      }
    },
    zonedNow () {
      void this.nowTick
      const parts = new Intl.DateTimeFormat('en-US', {
        timeZone: this.timezone,
        weekday: 'short',
        year: 'numeric',
        month: 'numeric',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        hourCycle: 'h23'
      }).formatToParts(new Date())
      const map = {}
      parts.forEach(part => { map[part.type] = part.value })
      return {
        weekday: map.weekday,
        weekdayIndex: WEEKDAY_INDEX[map.weekday],
        year: Number(map.year),
        month: Number(map.month),
        day: Number(map.day),
        hour: Number(map.hour),
        minute: Number(map.minute),
        minutes: Number(map.hour) * 60 + Number(map.minute)
      }
    },
    timeToMinutes (value) {
      if (!value || typeof value !== 'string') return null
      const [hours, minutes] = value.split(':').map(Number)
      if (Number.isNaN(hours) || Number.isNaN(minutes)) return null
      return hours * 60 + minutes
    },
    formatClock (value) {
      if (!value) return ''
      const [hours, minutes] = String(value).split(':')
      return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}`
    },
    formatDayList (days) {
      const selected = DAY_ORDER.filter(day => (days || []).includes(day))
      if (selected.length === 0) return ''
      if (selected.length === 7) return 'Every day'
      const indexes = selected.map(day => DAY_ORDER.indexOf(day))
      const consecutive = indexes.every((value, i) => i === 0 || value === indexes[i - 1] + 1)
      if (consecutive && selected.length >= 3) {
        return `${DAY_SHORT[selected[0]]}–${DAY_SHORT[selected[selected.length - 1]]}`
      }
      return selected.map(day => DAY_SHORT[day]).join(', ')
    },
    formatOnce (schedule) {
      if (!schedule.date) return 'Once'
      const date = new Date(schedule.date)
      const parts = new Intl.DateTimeFormat('en-GB', {
        timeZone: this.timezone,
        day: 'numeric',
        month: 'short',
        hour: '2-digit',
        minute: '2-digit',
        hourCycle: 'h23'
      }).formatToParts(date)
      const map = {}
      parts.forEach(part => { map[part.type] = part.value })
      return `Once on ${map.day} ${map.month} ${map.hour}:${map.minute}`
    },
    formatTiming (schedule) {
      switch (schedule.type) {
        case 'timespan':
          return `${this.formatClock(schedule.startTime)}–${this.formatClock(schedule.endTime)} daily`
        case 'daily':
          return `Every day at ${this.formatClock(schedule.time)}`
        case 'weekly': {
          const days = this.formatDayList(schedule.days)
          if (schedule.startTime && schedule.endTime) {
            return `${days} ${this.formatClock(schedule.startTime)}–${this.formatClock(schedule.endTime)}`
          }
          return `${days} at ${this.formatClock(schedule.time || schedule.startTime || '09:00')}`
        }
        case 'once':
          return this.formatOnce(schedule)
        case 'duration':
          return `${schedule.durationMinutes} min, on demand`
        default:
          return ''
      }
    },
    isInWindow (startTime, endTime, nowMinutes) {
      const start = this.timeToMinutes(startTime)
      const end = this.timeToMinutes(endTime)
      if (start === null || end === null) return false
      if (end > start) return nowMinutes > start && nowMinutes < end
      return nowMinutes > start || nowMinutes < end
    },
    weekdayName (index) {
      return ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'][index]
    },
    nextDailyLabel (time, now) {
      const target = this.timeToMinutes(time)
      if (target === null) return ''
      if (now.minutes < target) return `Next on today ${this.formatClock(time)}`
      return `Next on tomorrow ${this.formatClock(time)}`
    },
    nextTimespanLabel (startTime, now) {
      const start = this.timeToMinutes(startTime)
      if (start === null) return ''
      if (now.minutes < start) return `Next on today ${this.formatClock(startTime)}`
      return `Next on tomorrow ${this.formatClock(startTime)}`
    },
    nextWeeklyLabel (schedule, now) {
      const days = (schedule.days || []).map(day => {
        const map = { sunday: 0, monday: 1, tuesday: 2, wednesday: 3, thursday: 4, friday: 5, saturday: 6 }
        return map[day]
      }).filter(day => day !== undefined).sort((a, b) => a - b)
      if (!days.length) return 'Off'
      const time = schedule.startTime || schedule.time || '09:00'
      const target = this.timeToMinutes(time)
      for (let offset = 0; offset < 8; offset++) {
        const day = (now.weekdayIndex + offset) % 7
        if (!days.includes(day)) continue
        if (offset === 0 && target !== null && now.minutes >= target) continue
        if (offset === 0) return `Next on today ${this.formatClock(time)}`
        if (offset === 1) return `Next on tomorrow ${this.formatClock(time)}`
        return `Next on ${this.weekdayName(day)} ${this.formatClock(time)}`
      }
      return `Next on ${this.weekdayName(days[0])} ${this.formatClock(time)}`
    },
    isCurrentlyOn (schedule) {
      if (!schedule.enabled) return false
      const now = this.zonedNow()
      if (schedule.type === 'timespan') {
        return this.isInWindow(schedule.startTime, schedule.endTime, now.minutes)
      }
      if (schedule.type === 'weekly' && schedule.startTime && schedule.endTime) {
        const map = { sunday: 0, monday: 1, tuesday: 2, wednesday: 3, thursday: 4, friday: 5, saturday: 6 }
        const today = (schedule.days || []).some(day => map[day] === now.weekdayIndex)
        return today && this.isInWindow(schedule.startTime, schedule.endTime, now.minutes)
      }
      return false
    },
    isStatusActive (schedule) {
      return !!schedule.enabled
    },
    formatStatus (schedule) {
      if (!schedule.enabled) return 'Off'
      const now = this.zonedNow()
      if (this.isCurrentlyOn(schedule)) {
        return `On now · off at ${this.formatClock(schedule.endTime)}`
      }
      if (schedule.type === 'timespan') {
        return this.nextTimespanLabel(schedule.startTime, now)
      }
      if (schedule.type === 'daily') {
        return this.nextDailyLabel(schedule.time, now)
      }
      if (schedule.type === 'weekly') {
        return this.nextWeeklyLabel(schedule, now)
      }
      if (schedule.type === 'once') {
        if (!schedule.date) return 'On'
        const when = new Date(schedule.date)
        if (when.getTime() <= Date.now()) return 'Off'
        return `Next ${this.formatOnce(schedule).replace('Once on ', 'on ')}`
      }
      if (schedule.type === 'duration') {
        return 'On demand'
      }
      return 'On'
    },
    toggleMenu (scheduleId, event) {
      if (this.openMenuId === scheduleId) {
        this.closeMenu()
      } else {
        this.openMenuId = scheduleId
        const button = event.currentTarget
        const rect = button.getBoundingClientRect()
        this.menuPosition = {
          top: rect.bottom + 4,
          left: Math.max(8, rect.right - 120)
        }
      }
    },
    closeMenu () {
      this.openMenuId = null
      this.menuPosition = null
    },
    handleClickOutside (event) {
      if (!event.target.closest('.menu-container') && !event.target.closest('.ss-menu')) {
        this.closeMenu()
      }
    },
    onTypeChange () {
      this.formData.days = []
      this.formData.time = '09:00'
      this.formData.startTime = '09:00'
      this.formData.endTime = '17:00'
      this.formData.durationMinutes = 60
    },
    emitAction (action, payload) {
      if (this.socket) {
        this.socket.emit('widget-action', this.id, { action, payload })
      }
    },
    toggleSchedule (scheduleId) {
      const schedule = this.schedules.find(s => s.id === scheduleId)
      if (schedule) {
        this.emitAction(schedule.enabled ? 'disable' : 'enable', scheduleId)
      }
    },
    editSchedule (schedule) {
      this.closeMenu()
      this.editingSchedule = schedule
      this.showAdvanced = false
      this.formData = {
        ...schedule,
        payloadOnType: schedule.payloadOnType || 'bool',
        payloadOffType: schedule.payloadOffType || 'bool'
      }
      if (schedule.date) {
        const date = new Date(schedule.date)
        const year = date.getFullYear()
        const month = String(date.getMonth() + 1).padStart(2, '0')
        const day = String(date.getDate()).padStart(2, '0')
        const hours = String(date.getHours()).padStart(2, '0')
        const minutes = String(date.getMinutes()).padStart(2, '0')
        this.formData.date = `${year}-${month}-${day}T${hours}:${minutes}`
      }
      this.showAddDialog = true
    },
    copySchedule (schedule) {
      this.closeMenu()
      this.formData = {
        ...schedule,
        id: null,
        name: schedule.name + ' (Copy)',
        payloadOnType: schedule.payloadOnType || 'bool',
        payloadOffType: schedule.payloadOffType || 'bool'
      }
      this.editingSchedule = null
      this.showAdvanced = false
      this.showAddDialog = true
    },
    deleteSchedule (scheduleId) {
      this.closeMenu()
      if (confirm('Are you sure you want to delete this schedule?')) {
        this.emitAction('remove', scheduleId)
      }
    },
    triggerSchedule (scheduleId) {
      this.emitAction('trigger', scheduleId)
    },
    saveSchedule () {
      if (!this.formData.name) {
        alert('Please enter a schedule name')
        return
      }
      if (this.formData.type === 'once' && !this.formData.date) {
        alert('Please select a date and time for the one-time schedule')
        return
      }
      if (this.formData.type === 'weekly' && this.formData.days.length === 0) {
        alert('Please select at least one day for the weekly schedule')
        return
      }
      if (!this.validatePayload(this.formData.payloadOn, this.formData.payloadOnType)) {
        alert(`Invalid payload for type "${this.formData.payloadOnType}"`)
        return
      }
      if (this.needsOffPayload && !this.validatePayload(this.formData.payloadOff, this.formData.payloadOffType)) {
        alert(`Invalid off payload for type "${this.formData.payloadOffType}"`)
        return
      }

      const schedule = { ...this.formData }
      if (schedule.type === 'once' && schedule.date) {
        schedule.date = new Date(schedule.date).toISOString()
      }
      if (!schedule.id) {
        schedule.id = 'schedule-' + Date.now() + '-' + Math.random().toString(36).substr(2, 9)
      }

      this.emitAction(this.editingSchedule ? 'update' : 'add', schedule)
      this.closeDialog()
    },
    getPayloadPlaceholder (type) {
      const placeholders = {
        str: '"text"',
        num: '123',
        bool: 'true',
        json: '{"key":"value"}'
      }
      return placeholders[type] || ''
    },
    validatePayload (value, type) {
      if (!value && value !== 0 && value !== false) return false
      if (type === 'num') {
        return !isNaN(value)
      } else if (type === 'bool') {
        return value === 'true' || value === 'false' || value === true || value === false
      } else if (type === 'json') {
        try {
          JSON.parse(value)
          return true
        } catch (e) {
          return false
        }
      }
      return true
    },
    closeDialog () {
      this.showAddDialog = false
      this.editingSchedule = null
      this.showAdvanced = false
      this.formData = this.emptyForm()
    },
    openAddDialog () {
      this.editingSchedule = null
      this.showAdvanced = false
      this.formData = this.emptyForm()
      this.showAddDialog = true
    }
  }
}
</script>

<style scoped>
.simple-scheduler {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  color: #1f2328;
  background: #fff;
  border: 1px solid #e1e3e8;
  border-radius: 8px;
  padding: 14px 14px 6px;
  box-sizing: border-box;
}

.simple-scheduler *,
.ss-dialog *,
.ss-menu * {
  box-sizing: border-box;
}

.scheduler-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}

.scheduler-header h3 {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  color: #1f2328;
}

.btn-add {
  font: inherit;
  font-size: 13px;
  font-weight: 550;
  color: #1f2328;
  background: #fff;
  border: 1px solid #9ca3af;
  border-radius: 7px;
  padding: 5px 11px;
  min-height: 32px;
  cursor: pointer;
}

.loading-state,
.empty-state {
  padding: 16px 0 12px;
  color: #6b7280;
  font-size: 13px;
}

.loading-state p,
.empty-state p {
  margin: 0;
}

.schedule-list {
  display: flex;
  flex-direction: column;
}

.schedule-row {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 0;
  border-top: 1px solid #eceef1;
}

.schedule-info {
  flex: 1;
  min-width: 0;
}

.schedule-name {
  font-size: 15px;
  font-weight: 550;
  line-height: 1.3;
  color: #1f2328;
}

.schedule-timing {
  font-size: 13px;
  color: #4b5563;
  margin-top: 2px;
  line-height: 1.35;
  font-variant-numeric: tabular-nums;
}

.schedule-status {
  font-size: 12px;
  color: #4b5563;
  margin-top: 2px;
}

.schedule-status.active {
  color: #1f2328;
}

.status-dot {
  display: inline-block;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #9ca3af;
  margin-right: 5px;
  vertical-align: 1px;
}

.status-dot.on {
  background: #328453;
}

.schedule-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: none;
}

.toggle-switch {
  position: relative;
  width: 42px;
  height: 24px;
  border-radius: 12px;
  background: #e5e7eb;
  border: 1px solid #c7cbd1;
  padding: 0;
  flex: none;
  cursor: pointer;
}

.toggle-knob {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #fff;
  border: 1px solid #b6bbc2;
}

.toggle-switch.on {
  background: #1f2328;
  border-color: #1f2328;
}

.toggle-switch.on .toggle-knob {
  left: auto;
  right: 2px;
  border-color: #1f2328;
}

.btn-menu {
  background: none;
  border: none;
  color: #6b7280;
  font-size: 20px;
  line-height: 1;
  padding: 0 2px 0 4px;
  cursor: pointer;
}

.btn-play {
  width: 28px;
  height: 28px;
  border: 1px solid #c7cbd1;
  border-radius: 50%;
  background: #fff;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0;
}

.btn-play:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.play-icon {
  display: block;
  width: 0;
  height: 0;
  border-top: 5px solid transparent;
  border-bottom: 5px solid transparent;
  border-left: 8px solid #1f2328;
  margin-left: 2px;
}

.menu-container {
  position: relative;
}
</style>

<style>
.ss-dialog-overlay {
  position: fixed;
  inset: 0;
  background: rgba(31, 35, 40, 0.28);
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 70px 12px 16px;
  z-index: 999999;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  color: #1f2328;
}

.ss-dialog {
  background: #fff;
  border: 1px solid #e1e3e8;
  border-radius: 8px;
  width: 92%;
  max-width: 440px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  max-height: calc(100vh - 90px);
  overflow-y: auto;
}

.ss-dialog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #eceef1;
}

.ss-dialog-header h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 650;
}

.ss-dialog-close {
  background: none;
  border: none;
  color: #6b7280;
  font-size: 22px;
  line-height: 1;
  cursor: pointer;
  padding: 0;
}

.ss-dialog-body {
  padding: 14px 16px 4px;
}

.ss-field {
  margin-bottom: 12px;
}

.ss-field label {
  display: block;
  font-size: 13px;
  color: #4b5563;
  margin-bottom: 4px;
}

.ss-field input[type="text"],
.ss-field input[type="time"],
.ss-field input[type="number"],
.ss-field input[type="datetime-local"],
.ss-field select {
  width: 100%;
  border: 1px solid #c7cbd1;
  border-radius: 7px;
  padding: 8px 10px;
  font-size: 15px;
  background: #fff;
  min-height: 40px;
  color: #1f2328;
  font-family: inherit;
}

.ss-two {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.ss-days {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.ss-day {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 6px 8px;
  border: 1px solid #c7cbd1;
  border-radius: 7px;
  font-size: 13px;
  color: #1f2328;
  background: #fff;
}

.ss-advanced-toggle {
  display: flex;
  align-items: center;
  gap: 6px;
  background: none;
  border: none;
  padding: 0;
  margin: 2px 0 12px;
  font: inherit;
  font-size: 13px;
  color: #4b5563;
  cursor: pointer;
}

.ss-payload {
  display: flex;
  gap: 8px;
}

.ss-payload select {
  width: 110px;
  flex: none;
}

.ss-enable {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: #4b5563;
  margin-bottom: 12px;
}

.ss-dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid #eceef1;
}

.ss-btn {
  font: inherit;
  font-size: 14px;
  font-weight: 550;
  border-radius: 7px;
  border: 1px solid #9ca3af;
  background: #fff;
  color: #1f2328;
  padding: 7px 16px;
  min-height: 38px;
  cursor: pointer;
}

.ss-btn-save {
  border: 2px solid #1f2328;
  font-weight: 650;
}

.ss-menu {
  position: fixed;
  background: #fff;
  border: 1px solid #e1e3e8;
  border-radius: 8px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  min-width: 120px;
  z-index: 999999;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

.ss-menu-item {
  display: block;
  width: 100%;
  padding: 10px 12px;
  background: #fff;
  border: none;
  text-align: left;
  cursor: pointer;
  font-size: 14px;
  color: #1f2328;
}

.ss-menu-item:hover {
  background: #f6f7f8;
}

.ss-menu-delete {
  color: #6b7280;
}
</style>
