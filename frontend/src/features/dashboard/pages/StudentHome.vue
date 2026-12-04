<script setup lang="ts">
import DailyCheckIn from "../../check-in/DailyCheckIn.vue";
import { onMounted, ref } from "vue";
import { useI18n } from "vue-i18n";
import { progressApi } from "../../learning/progress";
import type { LearningItem } from "../../learning/progress";
import { learningApi } from "../../learning/api";
import type { Course } from "../../learning/types";
import { assignmentApi } from "../../assignments/api";
import type { Assignment } from "../../assignments/types";
import AsyncState from "../../../shared/ui/AsyncState.vue";
const { t } = useI18n(),
  courses = ref<Course[]>([]),
  work = ref<Assignment[]>([]),
  resume = ref<LearningItem | null>(null),
  busy = ref(true),
  error = ref("");
async function load() {
  busy.value = true;
  error.value = "";
  try {
    const [c, a, r] = await Promise.all([
      learningApi.courses({ current: 1, pageSize: 3 }),
      assignmentApi.list(1, "", undefined, false, 3),
      progressApi.resume(),
    ]);
    resume.value = r;
    courses.value = c.rows;
    work.value = a.rows;
  } catch (e) {
    error.value = (e as Error).message;
  } finally {
    busy.value = false;
  }
}
onMounted(load);
</script>
<template>
  <section>
    <div class="course-banner">
      <span aria-hidden="true">📖</span>
      <div>
        <p class="eyebrow">
          {{ t("dashboard.student") }}
        </p>
        <h1>{{ t("dashboard.studentTitle") }}</h1>
        <p>{{ t("dashboard.studentIntro") }}</p>
      </div>
    </div>
    <DailyCheckIn />
    <AsyncState :loading="busy" :error="error" @retry="load">
      <section v-if="resume" class="panel learning-progress">
        <h2>📖 {{ t("progress.resume") }}</h2>
        <p>{{ resume.courseTitle }}</p>
        <p>{{ t("progress.lastChapter", { title: resume.chapterTitle }) }}</p>
        <RouterLink
          class="button-link"
          :to="{
            path: '/student/courses/' + resume.courseId,
            query: { chapterId: resume.chapterId },
          }"
        >
          {{ t("progress.resume") }} →
        </RouterLink>
      </section>
      <div class="dashboard-grid">
        <section class="panel">
          <h2>
            <span aria-hidden="true">🌱 </span>{{ t("encouragement.title") }}
          </h2>
          <p>{{ t("encouragement.homeHelp") }}</p>
          <RouterLink to="/student/encouragement">
            {{
              t("encouragement.view")
            }}
          </RouterLink>
        </section>
        <section class="panel">
          <h2><span aria-hidden="true">💡 </span>{{ t("business.title") }}</h2>
          <p>{{ t("business.homeHelp") }}</p>
          <RouterLink class="button-link" to="/student/business">
            {{ t("business.title") }} <span aria-hidden="true">→</span>
          </RouterLink>
        </section>
        <section class="panel">
          <h2>
            <span aria-hidden="true">😊 </span>{{ t("efficacy.checkIn") }}
          </h2>
          <p>{{ t("mood.homeHelp") }}</p>
          <RouterLink class="button-link" to="/student/mood">
            {{ t("efficacy.checkIn") }} →
          </RouterLink>
        </section>
        <section class="panel">
          <h2><span aria-hidden="true">📄 </span>{{ t("assignment.myWork") }}</h2>
          <p v-if="!work.length">
            {{ t("assignment.empty") }}
          </p>
          <RouterLink
            v-for="a in work"
            :key="a.id"
            class="dashboard-row"
            :to="'/student/assignments/' + a.id"
          >
            <strong>{{ a.title }}</strong><span>{{
              t("assignment." + (a.myStatus || "notStarted"))
            }}</span>
          </RouterLink><RouterLink to="/student/assignments">
            {{ t("assignment.myWork") }} →
          </RouterLink>
        </section>
        <section class="panel">
          <h2><span aria-hidden="true">📱 </span>{{ t("myCourses") }}</h2>
          <p v-if="!courses.length">
            {{ t("dashboard.emptyCourses") }}
          </p>
          <RouterLink
            v-for="c in courses"
            :key="c.id"
            class="dashboard-row"
            :to="'/student/courses/' + c.id"
          >
            <strong>{{ c.title }}</strong><span aria-hidden="true">→</span>
          </RouterLink>
          <RouterLink to="/student/courses">
            {{ t("dashboard.continueLearning") }} →
          </RouterLink>
        </section>
      </div>
    </AsyncState>
  </section>
</template>

<style scoped>
.dashboard-grid {
  align-items: start;
}
</style>
