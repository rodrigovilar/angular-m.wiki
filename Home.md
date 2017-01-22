Angular M empowers Angular 2 templates with directives based on domain model elements, such as, entity, properties, relationships and enumerations.


For instance, instead of writing a complete form, such as: 

    <form [formGroup]="myForm" (ngSubmit)="onSubmit(myForm.value)">
        <label for="name">Name</label>
        <input type="text" id="name" placeholder="Name" [formControl]="name]">
        <br>
        <label for="age">Age</label>
        <input type="number" id="age" placeholder="Age" [formControl]="age]">
        <br>
        <label for="address">Address</label>
        <input type="text" id="address" placeholder="Address" [formControl]="address]">
        <br>
      <input type="submit" value="Create {{ entityType.singular | titleCase }}">
    </form> 


a programmer can define generic forms:

    <form [formGroup]="myForm" (ngSubmit)="onSubmit(myForm.value)">

      <div 
        *ngFor="let propertyType of entityType.propertyTypes" 
        [mgPropertyType]="'form_line'" 
        [propertyType]="propertyType" 
        [mgForm]="myForm"></div>

      <input type="submit" value="Create {{ entityType.singular | titleCase }}">
    </form> 

And generic form fields:

    <label for="{{propertyType.name}}">{{propertyType.name | titleCase}}</label>
    <input type="{{configuration.inputType}}" id="{{propertyType.name}}" 
        placeholder="{{propertyType.name | titleCase}}" [formControl]="mgFormControl" ngModel>
    <br>

Connecting them with rules:

    propertyTypeRule('form_line', '*', 'matricula', null, FormLineComponent, { inputType: 'number' })
    propertyTypeRule('form_line', '*', '*',         null, FormLineComponent, { inputType: 'text' })

In doing so, these generic components can be easily reused for distinct forms.

mg: 

Available directives:

Directive details 
- Available objets for each directive