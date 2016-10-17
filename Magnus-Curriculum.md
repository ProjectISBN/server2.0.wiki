public ArrayList<Curriculum> getCurriculum() throws IllegalAccessException {

        ResultSet resultSet = null;
        ArrayList<Curriculum> results = null;

        try {
            PreparedStatement getCurriculum = conn.prepareStatement("Select * From Curricullum Where CurricullumID = ?");

            resultSet = getCurriculum.executeQuery(sql);

            while ( resultSet.next() ) {
                results.add(new Curriculum(
                        resultSet.getInt("CurriculumID"),
                        resultSet.getString("School"),
                        resultSet.getString("Education"),
                        resultSet.getInt("Semester")
                ));
            }
        }
        catch ( SQLException sqlException ){
            System.out.println(sqlException.getMessage());
        }
        return results;