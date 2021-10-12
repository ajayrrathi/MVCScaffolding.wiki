Steps for adding more Entities in the Project
1)	Add the required entity to “MasterProject.Core” class in the Entities folder
2)	Open file “AppDBContext.cs” in project “MasterProject.Infrastructure”. It is in data folder in the project.
            a.	Add Property for the new entity e.g. public DbSet<entity.Address> Addresses { get; set; }
            b.	Add entity to module builder e.g. 
                 modelBuilder.Entity<entity.Address>()
                     .Property(s => s.CreatedOn)
                     .HasDefaultValueSql("GETDATE()");
3)	Go to project MVCScaffolding, right click on folder “Controllers” and select  “New”  “New Scaffolding item…”  “MVC Controller with View, using Entity Framework” 
4)	Specify the model as the entity that you want to add, select the “AppDBContext” in the namespace “MasterProject.Infrastructure.Data”.
5)	Verify the Controller Name and if required change it. 
6)	Once you click “Ok” system will create controller and View for the entity. System use reflection to generate the controller and view for the project. 
7)	Run the project. You can access your entity by using entry name in URL e.g. Add “addresses” for address (https://localhost:xxxxx/Addresses)
