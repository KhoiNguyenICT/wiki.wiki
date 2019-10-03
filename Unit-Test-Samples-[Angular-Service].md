## **session.service.spec.ts**
```sh
import { TestBed, inject } from '@angular/core/testing'

import { SessionService } from './session.service'
import { storage } from 'utils/local-storage'

describe('SessionService', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        SessionService,
        { provide: storage, useValue: { set: {} } }
      ]
    })
  })

  it('should be created', inject([SessionService], (service: SessionService) => {
    expect(service).toBeTruthy()
  }))

  it('#refreshSession should be refresh session data', inject([SessionService, storage], (service: SessionService) => {
    spyOn(storage, 'set')
    service.refreshSession({ mockKey: '123'})
    expect(storage.set).toHaveBeenCalledWith('Newsroom', { mockKey: '123'})
  }))

  it('#get should be return value of input key in localstorage', inject([SessionService, storage], (service: SessionService) => {
    spyOn(storage, 'get').and.returnValue({mockKey: '123'})
    let mockValue = service.get('mockKey')
    expect(mockValue).toBe('123')
  }))

  it('#set should be set value of input key to lacalstorage', inject([SessionService, storage], (service: SessionService) => {
    spyOn(storage, 'set')
    service.set('mockKey', '456')
    expect(storage.set).toHaveBeenCalledWith('Newsroom', { mockKey: '456' })
  }))

  it('#setValues should be set values to localstorage', inject([SessionService, storage], (service: SessionService) => {
    spyOn(storage, 'set')
    service.setValues({['mockKey']: '123', ['mockey2']: '456'})
    expect(storage.set).toHaveBeenCalledWith('Newsroom', { mockKey: '123', mockey2: '456' })
  }))

  it('#remove should be remove values to localstorage', inject([SessionService, storage], (service: SessionService) => {
    spyOn(storage, 'set')
    service.remove(['mockKey'])
    expect(storage.set).toHaveBeenCalledWith('Newsroom', {})
  }))
})
```
## **session.service.ts**
```sh
import {
  Injectable
} from '@angular/core'
import {
  storage
} from 'utils/local-storage'

@Injectable()
export class SessionService {

  private appDataStorageKey = 'Newsroom'
  private sessionData

  constructor() {
    this.init()
  }

  refreshSession(data) {
    this.sessionData = data
    this.sync()
  }

  get(key: string) {
    const sessionData = storage.get(this.appDataStorageKey) || {}
    const value = sessionData[key]
    return value
  }

  set(key: string, value: any) {
    this.sessionData[key] = value
    this.sync()
  }

  setValues(values: {
    [key: string]: any
  }) {
    for (let key in values) {
      if (values.hasOwnProperty(key)) {
        this.sessionData[key] = values[key]
      }
    }
    this.sync()
  }

  remove(keys: string[]) {
    keys.forEach(k => {
      delete this.sessionData[k]
    })
    this.sync()
  }

  sync() {
    storage.set(this.appDataStorageKey, this.sessionData)
  }

  private init() {
    this.sessionData = storage.get(this.appDataStorageKey) || {}
  }

}
```