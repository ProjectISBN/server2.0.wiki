


package model;

/**
 * Created by magnusrasmussen on 12/10/2016.
 */
public class Curriculum {

    String school, education;
    int curriculum, semester;

    public Curriculum(){

    }
    public Curriculum(int curriculum, String school, String education, int semester) {
        this.curriculum = curriculum;
        this.school = school;
        this.education = education;
        this.semester = semester;
    }

    public int getCurriculum() { return curriculum; }

    public void setCurriculum(int curriculum) { this.curriculum = curriculum; }

    public String getSchool() {
        return school;
    }

    public void setSchool(String school) {
        this.school = school;
    }

    public String getEducation() {
        return education;
    }

    public void setEducation(String education) {
        this.education = education;
    }

    public int getSemester() {
        return semester;
    }

    public void setSemester(int semester) {
        this.semester = semester;
    }

    @Override
    public String toString() {
        return "Curriculum{" + curriculum + '\'' +
                "school='" + school + '\'' +
                ", education='" + education + '\'' +
                ", semester=" + semester +
                '}';
    }
}