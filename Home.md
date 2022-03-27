Welcome to the JAP wiki!
/*
			jpa이라는 능동적 query 테스트
		 	EntityManagerFactory persistence.xml에서 persistence-unit name 이름을 가지고
		 	entity class list에 있는 entity 등록해둔 애들을 가지고 와서 처리해줌
		 
		 	EntityManager 를 통해 엔티티를 데이터베이스에 등록/슈종/삭제/조회 할 수 있다.
		 	EntityManager 데이터베이스 커넥션과 밀접한 관계가 있으므로 스레드간에 공유하거나 재사용하면 안된다.
		 	사용하고 꼭 엔티티 매너지
		 	em.close(); // 엔티티 매니저 종료
		 
		 	어플리케이션을 종료할 때 엔티티 매니저 팩토리도 종료
		 	emf.close(); // 엔티티 매니저 팩토리 종료
		 */
		EntityManagerFactory emf = Persistence.createEntityManagerFactory("imj3_egov");
		EntityManager em = emf.createEntityManager();
		EntityTransaction tx =em.getTransaction();
		List<MailCategoryVO> mailList = null;
		try{
		/*
		 	jpql문법 select alias from @Entity한 entity 
		 	em.createQuery(jpql문법, 엔티티 클래스)를 넘겨줌
		 	setFirstResult(값); : limit 첫번째 인자를 받는다고 생각하면 됨
		 	setMaxResults(값); : limit 최대값을 받는다고 생각하면 됨
		 	.getResultList(); : 이 값을 list형태로 반환해줌
		 	
		 	jpql이 좋은점은 어떤 벤더를 쓰더라도 jdbc를 이용해서 추상적 메서드를 실제 그 db에서 사용하는 문법으로
		 	만들어주는 기능이 있음 그래서 벤더에 신경쓰지 않고 query를 날릴 수 있음
		 	단점으로는 간단한 query는 쉽게 가능하지만 복잡한 쿼리는 사용하기 좀 까탈스러움 
		 	
			JPA는 추상화된 데이터 접근 계층을 제공하기 때문에 특정 벤더에 종속적이지 않음.
			설정 파일에서 JPA에게 어떤 DB를 사용하고 있는지를 알려주기만 하면 얼마든지 DB를 바꿀 수 있음.
		 */
		String jpql = "select m from MailCategoryVO m order by idx asc";
		
			mailList = em.createQuery(jpql, MailCategoryVO.class)
				.setFirstResult(startOffset-1)
				.setMaxResults(5)
				.getResultList();
			System.out.println(mailList);
		}catch(Exception e) {
			
		}finally {
			if(em != null) {
				em.close();
			}
			if(emf != null) {
				emf.close();
			}
		}