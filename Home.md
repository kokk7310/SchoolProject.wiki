## SchoolProject
### 1.학년/학기별 이수 총 학점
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
		
	return jdbcTemplateObject.query(sqlStatement,new SchoolMapper()); // database에 통해 나온 결과값 리턴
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
위 코드는 학년/학기별 이수 총 학점을 출력하기 위한 코드입니다. SchoolDAO에서 Database에 접근한 후 SchoolMapper클래스를 통하여 
결과 값을 받아옵니다.그리고 SchoolController클래스에서 List 객체로 받아온후 model에 저장합니다.

----------------------------------------------------------------------------------------------

### 2.수강신청
<pre><code>
### SchoolController.class

@RequestMapping("/applySubject")  //수강 신청
public String applySubject(Model model,School school){
	schoolService.setApplySubject_service(school);
	return "successApply";
}


### SchoolService.class

public boolean setApplySubject_service(School school){  //수강신청
	return schoolDAO.setApplySubject_dao(school);
}


### SchoolDAO.class
public Boolean setApplySubject_dao(School school){
	String sqlStatement ="INSERT INTO school 
                                (`year`,`semester`,`subject`,`subjectcode`,`partition`,`score`) VALUES(?,?,?,?,?,?)";
			
	int year=2017;
	int semester=1;
	int score=school.getScore();
	String subject=school.getSubject();
	String subjectcode=school.getSubjectCode();
	String partition=school.getPartition();
	return (jdbcTemplateObject.update(sqlStatement,new Object[]  // database에 데이터 주입 
                                              {year,semester,subject,subjectcode,partition,score})==1);
			
}
</code></pre>
위 코드는 수강신청을 하기 위한 코드입니다. SchoolController클래스에서 웹페이지에서 submit한 데이터를 School객체에 값을 저장합니다.
그리고 그 객체를 SchoolDAO클래스에서 그 값을 jdbcTemplateObject.update()함수를 통해서 Database에 주입해줍니다.