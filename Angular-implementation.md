contact.service.ts

```js
export class ContactService {

  constructor(private http: HttpClient) { }

  postMessage(uploadData: FormData) {
    return this.http.post(<mail-it-url> + '<alias>', uploadData,
      { responseType: 'text'}).pipe(
        map(
        (response: any) => {
          if (response) {
            return response;
          }
        },
        (error: any) => {
            return error;
        },
      )
    )
  }

}
```

contact.component.ts

```js
export class ContactComponent implements OnInit {

  formGroup: FormGroup | undefined;
  key = environment.recaptcha.siteKey;
  production = environment.production;
  spinner: boolean | undefined;
  files: File[] = [];

  constructor(private contact: ContactService, private toastService: ToastService) { }

  ngOnInit(): void {
    this.spinner = false;
    this.formGroup = new FormGroup({
      replyTo: new FormControl('', [Validators.required, Validators.email]),
      subject: new FormControl('', [Validators.required]),
      message: new FormControl('', [Validators.required]),
      files: new FormControl(''),
    })
    if (this.production) {
      this.formGroup.addControl('captcha', new FormControl('', [Validators.required]));
    }
  }

  ngAfterViewInit() {
    document.getElementById("files-input")!
      .addEventListener('change', this.onFileChange.bind(this));
  }

  onSubmit(formData: any) {
    this.spinner = true;

    const uploadData: FormData = new FormData();
    uploadData.append('replyTo', formData.replyTo);
    uploadData.append('subject', formData.subject);
    uploadData.append('message', formData.message);
    uploadData.append('fromApplication', "mail-it");
    for (let i = 0; i <  this.files.length; i++)  {
      uploadData.append("files[]",  this.files[i]);
    }

    this.contact.postMessage(uploadData).subscribe(response => {
      this.toastService.show('Thank you, your message has been sent !', { classname: 'toast-success' });
      this.spinner = false;
      this.formGroup?.reset()
    }, error => {
      this.toastService.show("Sorry an error has occurred, please try again later.", { classname: 'toast-danger', delay: 5000 });
      this.spinner = false;
    })
  }

  onFileChange(event: Event)  {
    const files = (event.target as HTMLInputElement).files;
    if (files) {
      for (var i = 0; i < files.length; i++)  {
        this.files.push(files[i]);
      }
    }
  }

}
```

contact.component.html

```html
<div class="mb-4 px-2 mx-auto" style="max-width: 600px;" *ngIf="formGroup">
  <form [formGroup]="formGroup" (ngSubmit)="onSubmit(formGroup.value)">
    <div class="form-group mb-2">
      <label class="mb-1">Email</label>
      <input type="email" class="form-control" formControlName="replyTo">
    </div>
    <div class="form-group mb-2">
      <label class="mb-1">Subject</label>
      <input type="text" class="form-control" formControlName="subject">
    </div>
    <div class="form-group mb-2">
      <label class="mb-1">Comment</label>
      <textarea rows="6" class="form-control" formControlName="message"></textarea>
    </div>
    <div class="form-group mb-2">
      <label class="mb-1">Files</label>
      <input type="file" class="form-control bg-dark border-dark" style="color: #e8e6e3"
              multiple placeholder="Upload files" formControlName="files" id="files-input">
    </div>
    <div class="mb-2 mt-3" *ngIf="production">
      <re-captcha formControlName="captcha" [siteKey]="key"></re-captcha>
    </div>
    <div class="d-grid gap-2">
      <button type="submit" class="btn btn-primary mt-2" [disabled]="!formGroup.valid || spinner">
        <span *ngIf="spinner" class="spinner-border spinner-border-sm" role="status"></span>
        {{ spinner ? 'Sending...' : 'Send' }}
      </button>
    </div>
  </form>
</div>
```