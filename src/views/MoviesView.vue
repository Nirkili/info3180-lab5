<script setup>
    import { ref, onMounted } from "vue"; 
    let movies = ref([]);

    onMounted(()=>{
        fetchMovies();
    });

    function fetchMovies(){
        fetch("/api/v1/movies",{
            method: 'GET'
        })
        .then(function (response){
            return response.json();
        })
        .then(function (data){
            movies.value = data;
        })
        .catch(error => {
            console.log("Error fetching movies: ", error);
        })
    }
</script>

<template>
    
    <div id = "mainContainer">
        <h1>Movies</h1>
        <div id = "movieContainer" >
            <div v-for="movie in movies" class="card">
                <div class="row g-0">
                    <div class="col-md-5">
                        <img :src="movie.poster" alt="Movie Poster" class ="img-fluid h-100 object-fit-cover">
                    </div>
                    <div class ="col-md-7">
                        <div class = "card-body">
                            <p class = "card-title">{{movie.title }}</p>
                            <p class = "card-text">{{ movie.description }}</p>

                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style>
    #movieContainer{
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
    }

    .card-title{
        font-weight: bold;
    }

    .card{
        display: flex;
        overflow: hidden;
        height: 200px;
        display: flex;
    }

    .row.g-0{
        display: flex;
        width: 100%;
        height:100%
    }

    img{
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
    .col-md-5 {
        height: 100%;
        flex: 0 0 40%;
    }

    .col-md-7 {
        height: 100%;
        overflow-y: auto;
        display: flex;
        flex-direction: column;
        flex: 1;
    }

    #mainContainer{
        padding: 0px 50px 30px;
    }

    

</style>