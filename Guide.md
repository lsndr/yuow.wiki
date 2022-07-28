## 1. Install Yuow

```
npm install yuow
```

`Yuow` requires Knex as a peer dependency. Make sure you have installed Knex of version 0.95 or greater.

## 2. Initialise 

```typescript
import { resolve } from 'path';
import { knex } = from 'knex';
import { uowFactory } from 'youw';

const knexClient = knex({
  client: 'sqlite3',
  connection: ':memory:',
  useNullAsDefault: true,
  migrations: {
    directory: resolve(__dirname, 'migrations'),
  },
});

const uow = uowFactory(knexClient);

await uow(async (ctx) => {
   // const customerRepository = ctx.getRepository(CustomerRepository);
   // const customer = new Customer(randomUUID(), 'John Doe');
   // customerRepository.add(customer);
});
```

In order to use Yuow with your domain model, you will need to create Data Mappers and Repositories for each of your aggregate roots.


## 3. Write a Data Mapper

Your Data Mapper must implement DataMapper interface from yuow package. Required methods are `insert`, `update` and `delete`. Fetching and hydration of domain model is also a necessary operation, but it is not as trivial, so you will need implement it on you own. 

```typescript
import { Customer, CustomerHydrator } from '../model';
import { DataMapper } from 'yuow';

class ProductDataMappper implements DataMapper<Customer> {
  private map(record: any) {
    return new CustomerHydrator({
      id: record.id,
      name: record.name,
    });
  }

  async findById(id: string): Promise<Customer | undefined> {
    const record = await this.knex
      .select('*')
      .from('customers')
      .where('id', id)
      .first();

    if (!record) {
      return;
    }

    const customer = this.map(record);

    this.setVersion(customer, record.version);

    return customer;
  }

 async insert(customer: Customer) {
    const version = this.getVersion(customer);

    const result = await this.knex
      .insert({
        id: customer.id,
        name: customer.name,
        version,
      })
      .into('customers');

    return (result[0] || 0) > 0;
  }

  async update(customer: Customer) {
    const version = this.increaseVersion(customer);

    const result = await this.knex('customers')
      .update({
        id: customer.id,
        name: customer.name,
        version,
      })
      .where('customers.id', customer.id)
      .andWhere('customers.version', version - 1);

    return result > 0;
  }

  async delete(customer: Customer) {
    const version = this.getVersion(customer);

    const result = await this.knex
      .delete()
      .from('customers')
      .where('customers.id', customer.id)
      .andWhere('customers.version', version);

    return result > 0;
  }
}
```

Insert, update and delete must always return a boolean status of operation. This is necessary for `Yuow` to handle optimistic concurrency control.

`FindById` is not required by DataMapper interface but is implemented by us in order to hydrate domain model. As you can see, we use `CustomerHydrator` class instead of `Customer`, since `Customer` has a protected constructor in order to protect its invariants.

You could also notice, that we use `setVersion`, `getVersion` and `increaseVersion` methods. These methods are helpers for handling optimistic concurrency control. You can avoid using them if you are going to use global transactions and pessimistic locks.

## 3. Create a simple Repository and connect it to Data Mapper

Your Repository must extend an abstract Repository class from yuow package. It requires you just to pass a reference to your Data Mapper constructor and define a method to extract identity from your model.

```typescript
import { Repository } from 'yuow';
import { CustomerDataMapper } from '../data-mappers/customer.data-mapper';
import { Customer } from '../model/customer';

export class CustomerRepository extends Repository<
  Customer,
  CustomerDataMapper
> {
  protected mapperConstructor = CustomerDataMapper;

  async findById(...args: Parameters<CustomerDataMapper['findById']>) {
    const result = await this.mapper.findById(...args);

    return this.propagate(result, 'loaded');
  }

  protected extractIdentity(customer: Customer) {
    return customer.id;
  }
}
```

We also implemented `findById` method, which literally just forwards calls to your data mapper and wraps them with `propagate` method before returning the result back.