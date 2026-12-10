# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM:
Create Spring Boot project with dependencies:

Spring Web

Spring Data JPA

Use MySQL Database

Configure application.properties with DB connection and JPA settings.

Create Movie entity with fields like id, title, genre, rating, and year.

Create MovieRepository interface extending JpaRepository.

Create MovieController to define REST endpoints for CRUD operations:

GET /movies

GET /movies/{id}

POST /movies

PUT /movies/{id}

DELETE /movies/{id}


## PROGRAM CODE (Main Files):

### application.properties
```
spring.application.name=movies

spring.datasource.url=jdbc:mysql://localhost:3306/moviesdb
spring.datasource.username=root
spring.datasource.password=PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

### Movie.java
```
package com.example.movies.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.Data;

@Data
@Entity
public class Movies {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int year;
    private double rating;

    public Movies(){}
}

```
### MovieRepository.java
```
package com.example.movies.repository;
import com.example.movies.entity.Movies;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movies,Long> {
}
```

### MovieController.java
```
package com.example.movies.controller;
import com.example.movies.entity.Movies;
import com.example.movies.repository.MovieRepository;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    private final MovieRepository movieRepository;

    public MovieController(MovieRepository movieRepository) {
        this.movieRepository = movieRepository;
    }

    @GetMapping
    public List<Movies> getAllMovies() {
        return movieRepository.findAll();
    }

    @GetMapping("/{id}")
    public Movies getMovieById(@PathVariable Long id) {
        return movieRepository.findById(id).orElse(null);
    }

    @PostMapping
    public Movies addMovie(@RequestBody Movies movie) {
        return movieRepository.save(movie);
    }

    @PutMapping("/{id}")
    public Movies updateMovie(@PathVariable Long id, @RequestBody Movies movie) {

        Movies existingMovie = movieRepository.findById(id).orElse(null);

        if (existingMovie != null) {
            existingMovie.setTitle(movie.getTitle());
            existingMovie.setGenre(movie.getGenre());
            existingMovie.setYear(movie.getYear());
            existingMovie.setRating(movie.getRating());

            return movieRepository.save(existingMovie);
        }

        return null;
    }

    @DeleteMapping("/{id}")
    public String deleteMovie(@PathVariable Long id) {

        movieRepository.deleteById(id);

        return "Movie deleted successfully";
    }
}
```

### OUTPUT:
# POST:
<img width="1440" height="900" alt="ex04post" src="https://github.com/user-attachments/assets/2eb01562-a74e-4151-8d64-22c811540385" />

# GET:
<img width="1440" height="900" alt="ex04get" src="https://github.com/user-attachments/assets/1828d55c-6939-43ac-8d69-875e2b882dd7" />

# PUT:
<img width="1440" height="900" alt="ex04put" src="https://github.com/user-attachments/assets/136863ea-59df-41a9-aa6c-388e10ca543f" />


# DELETE:
<img width="1440" height="900" alt="ex04delete" src="https://github.com/user-attachments/assets/1a0e624a-1e1d-46af-9fcb-ed82a86e31ca" />

# SQL:
<img width="1440" height="900" alt="ex04sql" src="https://github.com/user-attachments/assets/47a9763e-3879-4f39-8ea4-72802b2539e9" />
# RESULT
Thus, the Spring Boot application was successfully developed using Hibernate ORM and MySQL database integration. The Movie details were successfully stored, retrieved, updated, and deleted using REST API endpoints (POST, GET, PUT, and DELETE). Hence, CRUD operations were performed successfully.
