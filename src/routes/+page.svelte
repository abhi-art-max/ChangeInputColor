
<script>
    let inp = $state();
    let def = $state("Default Value");
    let color= $derived.by(()=>{
        if(inp==def)
        {
            return 'grey';
        }
        else
        {
            return 'white'; 
        }
    });
</script>

<div>
    <h1>Enter any text : </h1>
    <input type="text" bind:value={inp} style="background-color: {color};"/>
    <button onclick={() => def=inp}>Update</button>
</div>