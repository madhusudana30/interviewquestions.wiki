Hibernate "HHH000436 : Entity manager factory name (xyz) is already registered" .  If entity manager will be clustered or passivated, specify a unique value for property 'hibernate.ejb.entitymanager_factory_name'

Solution:
Load context file only once or do not repeat the code to create entity manager.


https://access.redhat.com/solutions/1238693