# Tutorial - Memo

## Prerequisites

* python 3.6 or later
* python module for virtual environment

## Preparation

### virtual environment

`python3 -m venv /path/to/new/virtual/environment`

`source /path/to/new/virtual/environment/bin/activate`

### update pip

`pip install -U pip`

### install Django into venv and create project

`pip install django`

`django-admin startproject handson`

### create admin for db

`python manage.py createsuperuser`

### create memo app

`cd handson`

`python manage.py startapp memo`

## Writing a Django Web-App

### Create first view and show URL routing

redirect to /memo and include memo/urls.py for further url handling

handson/urls.py should look like this now

```
from django.contrib import admin
from django.http import HttpResponseRedirect
from django.urls import path, include

urlpatterns = [
    path('', lambda r: HttpResponseRedirect('memo/')),
    path('memo/', include('memo.urls')),
    path('admin/', admin.site.urls),
]
```

in memo/views.py, add an `index` function (i.e. 'view handler') returning an HttpResponse("Hello, world.")

```
from django.shortcuts import render
from django.http import HttpResponse


def index(request):
    return HttpResponse("Hello, world.")
```
to map a request to "index" to the function, memo/urls.py should look like this

```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

### database handling

In handson/settings.py a SQLite Database is configured by default. works for now.
In handson/settings.py in INSTALLED_APPS all apps with datamodels are listed.

We create a Model for a Memo and one for an Attachment. memo/models.py should look like this now
```
from django.db import models

class Memo(models.Model):
    title = models.CharField(max_length=200)
    text  = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)

class Attachment(models.Model):
    memo = models.ForeignKey(Memo, on_delete=models.CASCADE)
    url = models.URLField()
    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)
```
The DateTimeFields are added automatically on creation of an Object.

To activate the new models, add `memo` to the INSTALLED_APPS, to make django aware of the models for database migration.

```
'memo.apps.MemoConfig'
```
    
After each model change (or creation), django must re-create the migrations, i.e. it's database management scripts.

`python manage.py makemigrations`

`python manage.py migrate`

register models with admin.
memo/admin.py
```
from django.contrib import admin

from .models import Memo, Attachment

admin.site.register(Memo)
admin.site.register(Attachment)
```

### add placeholder views to Create/Read/Update/Delete a memo and route URLs to each view

memo/views.py
```
from django.shortcuts import render


from django.http import HttpResponse


def index(request):
    return HttpResponse("All memos:")


def create_Memo(request):
    return HttpResponse("You are creating a memo.")


def read_Memo(request, memo_id):
    return HttpResponse("You are viewing memo %s." % memo_id)


def update_Memo(request, memo_id):
    return HttpResponse("You are updating memo %s." % memo_id)


def delete_Memo(request, memo_id):
    return HttpResponse("You are deleting memo %s." % memo_id)


def create_Attachment(request, memo_id):
    return HttpResponse("You are creating an attachment for memo %s." % memo_id)


def delete_Attachment(request, memo_id, attachment_id):
    return HttpResponse("You are deleting attachmend %s from memo %s." % (attachment_id, memo_id))
```

memo/urls.py
```
from django.urls import path

from . import views

app_name = 'memo'
urlpatterns = [
    path('', views.index, name='index'),
    path('create/', views.create_Memo, name='create_Memo'),
    path('<int:memo_id>/', views.read_Memo, name='read_Memo'),
    path('<int:memo_id>/update', views.update_Memo, name='update_Memo'),
    path('<int:memo_id>/delete', views.delete_Memo, name='delete_Memo'),
    path('<int:memo_id>/create_attachment', views.create_Attachment, name='create_Attachment'),
    path('<int:memo_id>/delete_attachment/<int:attachment_id>', views.delete_Attachment, name='delete_Attachment'),
]
```

After this, the URLs can be typed into the browser for testing.

### add HTML Django templates for a memo list (index) and to display a memo (read_memo)

fill memo/templates/memo/index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Memo overview</title>
</head>
<body>
    <h1>Memo</h1>
    <p><a href="{% url 'memo:create_Memo' %}">Create</a> a new memo!</p>
{% if memo_list %}
    <ul>
        {% for m in memo_list %}
        <li>
            <a href="{% url 'memo:delete_Memo' m.id %}">(D)</a>&nbsp;
            <a href="{% url 'memo:update_Memo' m.id %}">(E)</a>&nbsp;&nbsp;&nbsp;
            <a href="{% url 'memo:read_Memo' m.id %}">{{ m.title }}</a>
        </li>
        {% endfor %}
    </ul>
{% else %}
    <p>No memos!</p>
{% endif %}
</body>
</html>
```
 and read_memo.html with Django template language
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Memo {{ memo.id }}</title>
</head>
<body>
	<h1>
		<a href="{% url 'memo:delete_Memo' memo.id %}">(Delete)</a>&nbsp;
		<a href="{% url 'memo:update_Memo' memo.id %}">(Edit)</a>&nbsp;&nbsp;&nbsp;
		{{ memo.title }}
	</h1>
	<p>{{ memo.text }}</p>

{% if attachment_list %}
    <h2>Attached URLs:</h2>
    <ul>
        {% for a in attachment_list %}
        <li>
            <a href="{% url 'memo:delete_Attachment' memo.id a.id %}">(D)</a>&nbsp;&nbsp;&nbsp;
            <a href="{{ a.url }}">{{ a.url }}</a>
        </li>
        {% endfor %}
    </ul>
{% else %}
    <p>No attached URLs!</p>
{% endif %}

    <p><a href="{% url 'memo:create_Attachment' memo.id %}">Add URL</a></p>
    <p><a href="{% url 'memo:index' %}">Back to overview</a></p>
</body>
</html>
```

update memo/views.py to
```
from django.shortcuts import render, get_object_or_404

from django.http import HttpResponse

from .models import Memo, Attachment


def index(request):
    memo_list = Memo.objects.order_by('-modified_at')
    context = { 'memo_list': memo_list }
    return render(request, 'memo/index.html', context)


def create_Memo(request):
    return HttpResponse("You are creating a memo.")


def read_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    attachment_list = Attachment.objects.filter(memo_id=memo_id)
    return render(request, 'memo/read_memo.html', {'memo': memo, 'attachment_list': attachment_list})


def update_Memo(request, memo_id):
    return HttpResponse("You are updating memo %s." % memo_id)


def delete_Memo(request, memo_id):
    return HttpResponse("You are deleting memo %s." % memo_id)


def create_Attachment(request, memo_id):
    return HttpResponse("You are creating an attachment for memo %s." % memo_id)


def delete_Attachment(request, memo_id, attachment_id):
    return HttpResponse("You are deleting attachmend %s from memo %s." % (attachment_id, memo_id))
```

### Django forms to help generate HTML forms from models

memo/forms.py like this
```
from django import forms

from .models import Memo, Attachment

class MemoForm(forms.ModelForm):

    class Meta:
        model = Memo
        fields = ('title', 'text')


class AttachmentForm(forms.ModelForm):

    class Meta:
        model = Attachment
        fields = ('url',)
```

update memo/views.py
```
from django.shortcuts import render, get_object_or_404, redirect

from django.http import HttpResponse

from .models import Memo, Attachment
from .forms import MemoForm, AttachmentForm


def index(request):
    memo_list = Memo.objects.order_by('-modified_at')
    context = { 'memo_list': memo_list }
    return render(request, 'memo/index.html', context)


def create_Memo(request):
    if request.method == 'POST':
        memo_form = MemoForm(request.POST)
        if memo_form.is_valid():
            memo = memo_form.save()
            return redirect('memo:read_Memo', memo_id=memo.id)
    else:
        memo_form = MemoForm()
    return render(request, 'memo/create_update_memo.html', {'memo_form': memo_form})


def read_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    attachment_list = Attachment.objects.filter(memo_id=memo_id)
    return render(request, 'memo/read_memo.html', {'memo': memo, 'attachment_list': attachment_list})


def update_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    if request.method == 'POST':
        memo_form = MemoForm(request.POST, instance=memo)
        if memo_form.save():
            return redirect('memo:read_Memo', memo_id=memo_id)
    else:
        memo_form = MemoForm(instance=memo)
    return render(request, 'memo/create_update_memo.html', {'memo_form': memo_form})


def delete_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    memo.delete()
    return redirect('memo:index')


def create_Attachment(request, memo_id):
    return HttpResponse("You are creating an attachment for memo %s." % memo_id)


def delete_Attachment(request, memo_id, attachment_id):
    return HttpResponse("You are deleting attachmend %s from memo %s." % (attachment_id, memo_id))
```

memo/templates/memo/create_update_memo.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Edit Memo</title>
</head>
<body>
    <form method="post">
        {% csrf_token %}
        {{ memo_form.as_p }}
        <input type="submit" value="Save">
    </form>
</body>
</html>
```

### add views for attachment creation and deletion

Main difference from memo handling is the addition of a foreign key to relate the attachment to a memo.
memo/views.py
```
from django.shortcuts import render, get_object_or_404, redirect

from django.http import HttpResponse

from .models import Memo, Attachment
from .forms import MemoForm, AttachmentForm


def index(request):
    memo_list = Memo.objects.order_by('-modified_at')
    context = { 'memo_list': memo_list }
    return render(request, 'memo/index.html', context)


def create_Memo(request):
    if request.method == 'POST':
        memo_form = MemoForm(request.POST)
        if memo_form.is_valid():
            memo = memo_form.save()
            return redirect('memo:read_Memo', memo_id=memo.id)
    else:
        memo_form = MemoForm()
    return render(request, 'memo/create_update_memo.html', {'memo_form': memo_form})


def read_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    attachment_list = Attachment.objects.filter(memo_id=memo_id)
    return render(request, 'memo/read_memo.html', {'memo': memo, 'attachment_list': attachment_list})


def update_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    if request.method == 'POST':
        memo_form = MemoForm(request.POST, instance=memo)
        if memo_form.save():
            return redirect('memo:read_Memo', memo_id=memo_id)
    else:
        memo_form = MemoForm(instance=memo)
    return render(request, 'memo/create_update_memo.html', {'memo_form': memo_form})


def delete_Memo(request, memo_id):
    memo = get_object_or_404(Memo, pk=memo_id)
    memo.delete()
    return redirect('memo:index')


def create_Attachment(request, memo_id):
    if request.method == 'POST':
        attachment_form = AttachmentForm(request.POST)
        if attachment_form.is_valid():
            attachment = attachment_form.save(commit=False)
            attachment.memo_id = memo_id
            attachment.save()
            return redirect('memo:read_Memo', memo_id=memo_id)
    else:
        attachment_form = AttachmentForm()
    return render(request, 'memo/create_update_attachment.html', {'attachment_form': attachment_form})


def delete_Attachment(request, memo_id, attachment_id):
    attachment = get_object_or_404(Attachment, pk=attachment_id)
    attachment.delete()
    return redirect('memo:read_Memo', memo_id=memo_id)
```

/memo/templates/memo/create_update_attachment.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Add Attachment</title>
</head>
<body>
    <form method="post">
        {% csrf_token %}
        {{ attachment_form.as_p }}
        <input type="submit" value="Add">
    </form>
</body>
</html>
```
memo/urls.py
```
from django.urls import path

from . import views

app_name = 'memo'

urlpatterns = [
    path('', views.index, name='index'),
    path('create/', views.create_Memo, name='create_Memo'),
    path('<int:memo_id>/', views.read_Memo, name='read_Memo'),
    path('<int:memo_id>/update', views.update_Memo, name='update_Memo'),
    path('<int:memo_id>/delete', views.delete_Memo, name='delete_Memo'),
    path('<int:memo_id>/create_attachment', views.create_Attachment, name='create_Attachment'),
    path('<int:memo_id>/delete_attachment/<int:attachment_id>', views.delete_Attachment, name='delete_Attachment'),
]
```