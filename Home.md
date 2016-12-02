## SchoolProject
1.학년/학기별 이수 총 학점
<pre><code>
### SchoolController.class

@RequestMapping("/scoreCheck")  //학기별 이수 학점 조회
	public String getScoreCheck(Model model){
		
		List<School> schoolTotalScore=schoolService.getTotalScore();		
		model.addAttribute("schools",schoolTotalScore);
		
		return "scoreCheck";
	}


### SchoolService.class

public List<School> getTotalScore(){  //학기별 이수 학점 조회
		return schoolDAO.getTotalScore();
}


### SchoolDAO.class

public List getTotalScore(){  //학기별 이수 학점 조회
	String sqlStatement="SELECT  year, semester,sum(score) 'score'FROM school GROUP BY year, semester";
		
	return jdbcTemplateObject.query(sqlStatement,new SchoolMapper());
}


### SchoolMApper.class

public class SchoolMapper implements RowMapper<School>{

	@Override
	public School mapRow(ResultSet rs, int rowNum) throws SQLException {
		School school=new School();
		int year=Integer.parseInt(rs.getString("year"));
		int semester=Integer.parseInt(rs.getString("semester"));
		int score=Integer.parseInt(rs.getString("score"));
		
		school.setYear(year);
		school.setSemester(semester);						
		school.setScore(score);	
		
		return school;
	}

}
</code></pre>
위 코드는 학년/학기별 이수 총 학점을 출력가 위한 코드입니다. SchoolDAO에서 Database에 접근한 후 SchoolMapper클래스를 통하여 
결과 값을 받아옵니다.그리고 SchoolController클래스에서 List 객체로 받아온후 model에 저장합니다.
####등록한 아이디와 비밀번호를 Map에 저장한 후 그 값을 가져와서 로그인한 정보와 같은지 비교 하는 부분이다.####
----------------------------------------------------------------------------------------------
