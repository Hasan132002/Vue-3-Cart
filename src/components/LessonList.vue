<script>
import lessonsData from "@/data/lessons.js";

export default {
  name: "LessonList",
  data() {
    return {
      lessons: lessonsData,
      sortKey: "subject"
    };
  },
  computed: {
    sortedLessons() {
      return [...this.lessons].sort((a, b) =>
        a[this.sortKey] > b[this.sortKey] ? 1 : -1
      );
    }
  }
};
</script>
