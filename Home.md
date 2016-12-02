## SchoolProject
1.학년/학기별 이수 총 학점
<pre><code>
@RequestMapping("/scoreCheck")  //학기별 이수 학점 조회
	public String getScoreCheck(Model model){
		
		List<School> schoolTotalScore=schoolService.getTotalScore();		
		model.addAttribute("schools",schoolTotalScore);
		
		return "scoreCheck";
	}
	
@RequestMapping(value="/subjectList", method=RequestMethod.GET)//교과목 리스트
public String getSubjectList(Model model,School school){
		
	List<School> schoolSubjectList=schoolService.getSubjectList_service(school);
	model.addAttribute("schoolSubjectList",schoolSubjectList);
	return "subjectList";
}
</code></pre>
####등록한 아이디와 비밀번호를 Map에 저장한 후 그 값을 가져와서 로그인한 정보와 같은지 비교 하는 부분이다.####
----------------------------------------------------------------------------------------------
