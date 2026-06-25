# Online-voting-system-
================ FILE: pom.xml ================
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
    </parent>
    <groupId>com.internship</groupId>
    <artifactId>online-voting</artifactId>
    <version>1.0.0</version>
    <name>Online Voting System</name>
    
    <properties>
        <java.version>17</java.version>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.tomcat.embed</groupId>
            <artifactId>tomcat-embed-jasper</artifactId>
        </dependency>
        <dependency>
            <groupId>jakarta.servlet.jsp.jstl</groupId>
            <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
        </dependency>
        <dependency>
            <groupId>org.glassfish.web</groupId>
            <artifactId>jakarta.servlet.jsp.jstl</artifactId>
        </dependency>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>
</project>

================ FILE: src/main/resources/application.properties ================
spring.datasource.url=jdbc:mysql://localhost:3306/voting_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp
server.port=8080

================ FILE: src/main/java/com/internship/OnlineVotingApplication.java ================
package com.internship;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OnlineVotingApplication {
    public static void main(String[] args) {
        SpringApplication.run(OnlineVotingApplication.class, args);
    }
}

================ FILE: src/main/java/com/internship/entity/User.java ================
package com.internship.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.util.Set;

@Entity
@Data
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String username;
    
    @Column(unique = true, nullable = false)
    private String voterId;
    
    @Column(nullable = false)
    private String password;
    
    private String fullName;
    
    @ElementCollection(fetch = FetchType.EAGER)
    private Set<String> roles;
    
    private boolean hasVoted = false;
}

================ FILE: src/main/java/com/internship/entity/Candidate.java ================
package com.internship.entity;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "candidates")
public class Candidate {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    private String party;
    private String position;
    private int voteCount = 0;
}

================ FILE: src/main/java/com/internship/entity/Vote.java ================
package com.internship.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

@Entity
@Data
@Table(name = "votes")
public class Vote {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "user_id", nullable = false, unique = true)
    private User user;
    
    @ManyToOne
    @JoinColumn(name = "candidate_id", nullable = false)
    private Candidate candidate;
    
    private LocalDateTime timestamp = LocalDateTime.now();
}

================ FILE: src/main/java/com/internship/repository/UserRepository.java ================
package com.internship.repository;

import com.internship.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    boolean existsByVoterId(String voterId);
}

================ FILE: src/main/java/com/internship/repository/CandidateRepository.java ================
package com.internship.repository;

import com.internship.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface CandidateRepository extends JpaRepository<Candidate, Long> {
    List<Candidate> findAllByOrderByVoteCountDesc();
}

================ FILE: src/main/java/com/internship/repository/VoteRepository.java ================
package com.internship.repository;

import com.internship.entity.Vote;
import org.springframework.data.jpa.repository.JpaRepository;

public interface VoteRepository extends JpaRepository<Vote, Long> {
    boolean existsByUserId(Long userId);
}

================ FILE: src/main/java/com/internship/config/SecurityConfig.java ================
package com.internship.config;

import com.internship.service.CustomUserDetailsService;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    private final CustomUserDetailsService userDetailsService;

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/register", "/login", "/css/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/vote/**").hasRole("VOTER")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard", true)
                .permitAll()
            )
            .logout(logout -> logout
                .logoutSuccessUrl("/login?logout")
                .permitAll()
            )
            .userDetailsService(userDetailsService);
            
        return http.build();
    }
}

================ FILE: src/main/java/com/internship/service/CustomUserDetailsService.java ================
package com.internship.service;

import com.internship.entity.User;
import com.internship.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {
    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        
        return new org.springframework.security.core.userdetails.User(
                user.getUsername(),
                user.getPassword(),
                user.getRoles().stream().map(SimpleGrantedAuthority::new).collect(Collectors.toList())
        );
    }
}

================ FILE: src/main/java/com/internship/service/VotingService.java ================
package com.internship.service;

import com.internship.entity.Candidate;
import com.internship.entity.User;
import com.internship.entity.Vote;
import com.internship.repository.CandidateRepository;
import com.internship.repository.UserRepository;
import com.internship.repository.VoteRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Service
@RequiredArgsConstructor
public class VotingService {
    private final UserRepository userRepository;
    private final CandidateRepository candidateRepository;
    private final VoteRepository voteRepository;

    @Transactional
    public void castVote(Long userId, Long candidateId) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new RuntimeException("User not found"));
        
        if (user.isHasVoted()) throw new RuntimeException("User has already voted");
        
        Candidate candidate = candidateRepository.findById(candidateId)
                .orElseThrow(() -> new RuntimeException("Candidate not found"));
        
        Vote vote = new Vote();
        vote.setUser(user);
        vote.setCandidate(candidate);
        voteRepository.save(vote);
        
        candidate.setVoteCount(candidate.getVoteCount() + 1);
        candidateRepository.save(candidate);
        
        user.setHasVoted(true);
        userRepository.save(user);
    }
    
    public List<Candidate> getResults() {
        return candidateRepository.findAllByOrderByVoteCountDesc();
    }
    
    public long getTotalVotes() {
        return voteRepository.count();
    }
}

================ FILE: src/main/java/com/internship/controller/AuthController.java ================
package com.internship.controller;

import com.internship.entity.User;
import com.internship.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;
import java.util.Set;

@Controller
@RequiredArgsConstructor
public class AuthController {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @GetMapping("/login")
    public String login() { return "login"; }

    @GetMapping("/register")
    public String registerForm(Model model) {
        model.addAttribute("user", new User());
        return "register";
    }

    @PostMapping("/register")
    public String registerUser(@ModelAttribute User user, Model model) {
        if (userRepository.existsByVoterId(user.getVoterId())) {
            model.addAttribute("error", "Voter ID already registered");
            return "register";
        }
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        user.setRoles(Set.of("ROLE_VOTER"));
        userRepository.save(user);
        return "redirect:/login?registered";
    }
}

================ FILE: src/main/java/com/internship/controller/VotingController.java ================
package com.internship.controller;

import com.internship.entity.Candidate;
import com.internship.entity.User;
import com.internship.repository.CandidateRepository;
import com.internship.repository.UserRepository;
import com.internship.service.VotingService;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@Controller
@RequiredArgsConstructor
public class VotingController {
    private final VotingService votingService;
    private final CandidateRepository candidateRepository;
    private final UserRepository userRepository;

    @GetMapping("/dashboard")
    public String dashboard(@AuthenticationPrincipal UserDetails userDetails, Model model) {
        User user = userRepository.findByUsername(userDetails.getUsername()).orElseThrow();
        model.addAttribute("user", user);
        return "dashboard";
    }

    @GetMapping("/vote")
    public String votePage(Model model, @AuthenticationPrincipal UserDetails userDetails) {
        User user = userRepository.findByUsername(userDetails.getUsername()).orElseThrow();
        if (user.isHasVoted()) return "redirect:/dashboard?alreadyVoted";
        model.addAttribute("candidates", candidateRepository.findAll());
        return "vote";
    }

    @PostMapping("/vote")
    public String castVote(@RequestParam Long candidateId, 
                          @AuthenticationPrincipal UserDetails userDetails) {
        User user = userRepository.findByUsername(userDetails.getUsername()).orElseThrow();
        try {
            votingService.castVote(user.getId(), candidateId);
            return "redirect:/dashboard?voted";
        } catch (Exception e) {
            return "redirect:/vote?error=" + e.getMessage();
        }
    }

    @GetMapping("/results")
    public String results(Model model) {
        model.addAttribute("candidates", votingService.getResults());
        model.addAttribute("totalVotes", votingService.getTotalVotes());
        return "results";
    }
}

================ FILE: src/main/java/com/internship/controller/AdminController.java ================
package com.internship.controller;

import com.internship.entity.Candidate;
import com.internship.repository.CandidateRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
@RequestMapping("/admin")
@RequiredArgsConstructor
public class AdminController {
    private final CandidateRepository candidateRepository;

    @GetMapping("/candidates")
    public String manageCandidates(Model model) {
        model.addAttribute("candidates", candidateRepository.findAll());
        model.addAttribute("candidate", new Candidate());
        return "admin/candidates";
    }

    @PostMapping("/candidates")
    public String addCandidate(@ModelAttribute Candidate candidate) {
        candidateRepository.save(candidate);
        return "redirect:/admin/candidates";
    }

    @GetMapping("/candidates/delete/{id}")
    public String deleteCandidate(@PathVariable Long id) {
        candidateRepository.deleteById(id);
        return "redirect:/admin/candidates";
    }
}

================ FILE: src/main/webapp/WEB-INF/views/login.jsp ================
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html><head><title>Login</title></head>
<body>
<h2>Online Voting System</h2>
<c:if test="${param.error != null}"><p style="color:red">Invalid credentials</p></c:if>
<c:if test="${param.registered != null}"><p style="color:green">Registered successfully</p></c:if>
<form method="post" action="/login">
    <input type="text" name="username" placeholder="Username" required><br><br>
    <input type="password" name="password" placeholder="Password" required><br><br>
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
    <button type="submit">Login</button>
</form>
<p><a href="/register">Register as Voter</a></p>
</body></html>

================ FILE: src/main/webapp/WEB-INF/views/register.jsp ================
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html><head><title>Register</title></head>
<body>
<h2>Voter Registration</h2>
<c:if test="${error != null}"><p style="color:red">${error}</p></c:if>
<form method="post" action="/register">
    <input type="text" name="username" placeholder="Username" required><br><br>
    <input type="text" name="voterId" placeholder="Voter ID" required><br><br>
    <input type="text" name="fullName" placeholder="Full Name" required><br><br>
    <input type="password" name="password" placeholder="Password" required><br><br>
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
    <button type="submit">Register</button>
</form>
</body></html>

================ FILE: src/main/webapp/WEB-INF/views/dashboard.jsp ================
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html><head><title>Dashboard</title></head>
<body>
<h2>Welcome, ${user.fullName}</h2>
<c:if test="${param.voted != null}"><p style="color:green">Vote cast successfully!</p></c:if>
<c:if test="${param.alreadyVoted != null}"><p style="color:orange">You have already voted</p></c:if>
<c:if test="${!user.hasVoted}"><p><a href="/vote">Cast Your Vote</a></p></c:if>
<p><a href="/results">View Results</a></p>
<c:if test="${user.roles.contains('ROLE_ADMIN')}">
    <p><a href="/admin/candidates">Manage Candidates</a></p>
</c:if>
<form method="post" action="/logout">
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
    <button type="submit">Logout</button>
</form>
</body></html>

================ FILE: src/main/webapp/WEB-INF/views/vote.jsp ================
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html><head><title>Vote</title></head>
<body>
<h2>Cast Your Vote</h2>
<c:if test="${param.error != null}"><p style="color:red">${param.error}</p></c:if>
<form method="post" action="/vote">
    <c:forEach items="${candidates}" var="c">
        <input type="radio" name="candidateId" value="${c.id}" required>
        ${c.name} - ${c.party} (${c.position})<br><br>
    </c:forEach>
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
    <button type="submit">Submit Vote</button>
</form>
</body></html>

================ FILE: src/main/webapp/WEB-INF/views/results.jsp ================
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html><head><title>Results</title></head>
<body>
<h2>Election Results</h2>
<p><strong>Total Votes: ${totalVotes}</strong></p>
<table border="1">
    <tr><th>Rank</th><th>Candidate</th><th>Party</th><th>Votes</th></tr>
    <c:forEach items="${candidates}" var="c" varStatus="loop">
        <tr>
            <td>${loop.index + 1}</td>
            <td>${c.name}</td>
            <td>${c.party}</td>
            <td>${c.voteCount
