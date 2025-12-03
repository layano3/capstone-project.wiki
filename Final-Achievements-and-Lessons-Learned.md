## Final Achievements, Deployment & Lessons Learned

### **Final Achievements**

By the end of the Fall 2025 semester, our team successfully delivered several major features, transforming the original prototype into a functional, immersive experience:

- **Complete playable escape room** featuring interactive objects, math-based questions, XP rewards, and puzzle flow.
- **Functional profile page** integrated with Supabase, including XP bar, level calculation, student information, and achievements placeholder.
- **Teacher-facing dashboard UI**, providing structure for class lists, student profiles, and activity tracking.
- **Supabase backend setup**, including:
  - Student table
  - XP logs
  - Achievements metadata
  - Math question data structure
- **Scene development** using Blender assets.
- **Stable UI system**, fixed scaling issues, cleaned layout, and improved consistency across screens.

---
### **Lessons Learned**

Throughout this semester, we gained valuable insights into both technical and collaborative development:

- **UI scaling in Unity requires strict anchoring discipline.**
  Hardcoded values lead to unpredictable layouts; layout groups saved us many hours.
  
- **Supabase integration is straightforward but requires careful handling of async calls.**
  Fetching and rendering data must be handled cautiously to avoid blocking UI or incomplete loads.

- **Early scene organization prevents long-term confusion and merge conflicts.**

- **Client feedback cycles significantly improved the quality of the escape room mechanics.**

- **Time management is crucial with a heavy academic load.**
  Bi-weekly client meetings helped keep accountability and consistent progress.

- **Prototyping early avoids wasted work.**
  Building rough versions of interactions early helped us refine the final escape room flow.

- **Unity + Blender pipeline had a learning curve, but the resulting visual quality was worth it.**
