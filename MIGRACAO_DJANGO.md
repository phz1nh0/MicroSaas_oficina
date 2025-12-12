# Migração Flask → Django: Sistema de Assistência Técnica

## Visão Geral

Este documento detalha o passo a passo para migrar o projeto Flask existente para Django, aproveitando ao máximo a estrutura atual.

## Pré-requisitos

- Python 3.8+
- Django 4.2+
- djangorestframework
- django-cors-headers
- pymysql (se usar MySQL)

## Fase 1: Setup do Projeto Django

### 1.1 Criar estrutura base

```bash
# Na pasta Projeto_MicroSaas
cd Projeto_MicroSaas

# Criar projeto Django
django-admin startproject assistencia_tecnica .

# Criar apps Django
python manage.py startapp core
python manage.py startapp clientes
python manage.py startapp estoque
python manage.py startapp ordens
```

### 1.2 Instalar dependências

```bash
pip install django djangorestframework django-cors-headers python-dotenv pymysql
```

### 1.3 Configurar settings.py

```python
# assistencia_tecnica/settings.py
import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.getenv('SECRET_KEY', 'django-insecure-key-para-dev')

DEBUG = os.getenv('DEBUG', 'True') == 'True'

ALLOWED_HOSTS = ['*']

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'corsheaders',
    'core',
    'clientes',
    'estoque',
    'ordens',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'assistencia_tecnica.urls'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.getenv('DB_NAME', 'assistencia_tecnica'),
        'USER': os.getenv('DB_USER', 'root'),
        'PASSWORD': os.getenv('DB_PASSWORD', ''),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '3306'),
    }
}

# Configurações DRF
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticatedOrReadOnly',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}

# CORS
CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "http://127.0.0.1:3000",
]

# Static files
STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
```

### 1.4 Configurar URLs principais

```python
# assistencia_tecnica/urls.py
from django.contrib import admin
from django.urls import path, include
from django.http import JsonResponse

def health_check(request):
    return JsonResponse({'status': 'ok'})

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/health/', health_check),
    path('api/clientes/', include('clientes.urls')),
    path('api/estoque/', include('estoque.urls')),
    path('api/os/', include('ordens.urls')),
]
```

## Fase 2: Migração dos Models

### 2.1 Criar TimestampMixin

```python
# core/models.py
from django.db import models
from django.utils import timezone

class TimestampMixin(models.Model):
    criado_em = models.DateTimeField(auto_now_add=True)
    atualizado_em = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

### 2.2 Migrar Cliente

```python
# clientes/models.py
from django.db import models
from core.models import TimestampMixin

class Cliente(TimestampMixin):
    TIPO_PESSOA_CHOICES = [
        ('pessoa_fisica', 'Pessoa Física'),
        ('pessoa_juridica', 'Pessoa Jurídica'),
    ]

    STATUS_CHOICES = [
        ('ativo', 'Ativo'),
        ('inativo', 'Inativo'),
    ]

    nome = models.CharField(max_length=150, verbose_name='Nome')
    cpf_cnpj = models.CharField(max_length=14, unique=True, verbose_name='CPF/CNPJ')
    tipo_pessoa = models.CharField(
        max_length=20,
        choices=TIPO_PESSOA_CHOICES,
        default='pessoa_fisica',
        verbose_name='Tipo de Pessoa'
    )
    endereco = models.CharField(max_length=200, blank=True, verbose_name='Endereço')
    email = models.EmailField(blank=True, verbose_name='E-mail')
    telefone = models.CharField(max_length=20, verbose_name='Telefone')
    observacoes = models.TextField(blank=True, verbose_name='Observações')
    status = models.CharField(
        max_length=20,
        choices=STATUS_CHOICES,
        default='ativo',
        verbose_name='Status'
    )

    class Meta:
        verbose_name = 'Cliente'
        verbose_name_plural = 'Clientes'
        ordering = ['-criado_em']

    def __str__(self):
        return f"{self.nome} - {self.cpf_cnpj}"

    def clean_cpf_cnpj(self):
        """Remove formatação do CPF/CNPJ"""
        import re
        return re.sub(r'[^\d]', '', self.cpf_cnpj)
```

### 2.3 Migrar ProdutoEstoque

```python
# estoque/models.py
from django.db import models
from core.models import TimestampMixin

class ProdutoEstoque(TimestampMixin):
    codigo = models.CharField(max_length=20, unique=True, verbose_name='Código')
    nome = models.CharField(max_length=150, verbose_name='Nome')
    categoria = models.CharField(max_length=50, verbose_name='Categoria')
    descricao = models.TextField(blank=True, verbose_name='Descrição')
    quantidade = models.IntegerField(default=0, verbose_name='Quantidade')
    estoque_minimo = models.IntegerField(default=0, verbose_name='Estoque Mínimo')
    preco_custo = models.DecimalField(max_digits=10, decimal_places=2, default=0, verbose_name='Preço de Custo')
    preco_venda = models.DecimalField(max_digits=10, decimal_places=2, default=0, verbose_name='Preço de Venda')
    fornecedor = models.CharField(max_length=150, blank=True, verbose_name='Fornecedor')
    localizacao = models.CharField(max_length=100, blank=True, verbose_name='Localização')

    class Meta:
        verbose_name = 'Produto em Estoque'
        verbose_name_plural = 'Produtos em Estoque'
        ordering = ['-criado_em']

    def __str__(self):
        return f"{self.codigo} - {self.nome}"

    @property
    def status_estoque(self):
        if self.quantidade <= 0:
            return 'esgotado'
        elif self.quantidade <= self.estoque_minimo:
            return 'baixo'
        else:
            return 'normal'
```

### 2.4 Migrar OrdemServico

```python
# ordens/models.py
from django.db import models
from django.utils import timezone
from datetime import timedelta
from core.models import TimestampMixin
from clientes.models import Cliente

class OrdemServico(TimestampMixin):
    STATUS_CHOICES = [
        ('aguardando', 'Aguardando'),
        ('em_reparo', 'Em Reparo'),
        ('pronto', 'Pronto'),
        ('entregue', 'Entregue'),
        ('cancelado', 'Cancelado'),
    ]

    PRIORIDADE_CHOICES = [
        ('baixa', 'Baixa'),
        ('normal', 'Normal'),
        ('alta', 'Alta'),
        ('urgente', 'Urgente'),
    ]

    numero_os = models.CharField(max_length=20, unique=True, verbose_name='Número OS')
    cliente = models.ForeignKey(Cliente, on_delete=models.CASCADE, related_name='ordens_servico', verbose_name='Cliente')
    tipo_aparelho = models.CharField(max_length=50, verbose_name='Tipo de Aparelho')
    marca_modelo = models.CharField(max_length=100, verbose_name='Marca/Modelo')
    imei_serial = models.CharField(max_length=100, blank=True, verbose_name='IMEI/Serial')
    cor_aparelho = models.CharField(max_length=50, blank=True, verbose_name='Cor do Aparelho')
    problema_relatado = models.CharField(max_length=400, verbose_name='Problema Relatado')
    diagnostico_tecnico = models.CharField(max_length=400, blank=True, verbose_name='Diagnóstico Técnico')
    prazo_estimado = models.IntegerField(default=3, verbose_name='Prazo Estimado (dias)')
    valor_orcamento = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True, verbose_name='Valor Orçamento')
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='aguardando', verbose_name='Status')
    prioridade = models.CharField(max_length=20, choices=PRIORIDADE_CHOICES, default='normal', verbose_name='Prioridade')
    observacoes = models.TextField(blank=True, verbose_name='Observações')

    class Meta:
        verbose_name = 'Ordem de Serviço'
        verbose_name_plural = 'Ordens de Serviço'
        ordering = ['-criado_em']

    def __str__(self):
        return f"OS {self.numero_os} - {self.cliente.nome}"

    @property
    def prazo_limite(self):
        return self.criado_em + timedelta(days=self.prazo_estimado)

    @property
    def atrasada(self):
        return timezone.now() > self.prazo_limite and self.status not in ['entregue', 'cancelado']

    @classmethod
    def gerar_proximo_numero_os(cls):
        ultimo = cls.objects.order_by('-id').first()
        if not ultimo or not ultimo.numero_os:
            return "#OS0001"

        numero = ultimo.numero_os.replace('#', '').replace('OS', '')
        try:
            prox = int(numero) + 1
        except ValueError:
            prox = 1
        return f"#OS{prox:04d}"
```

## Fase 3: Criar Serializers DRF

### 3.1 Cliente Serializer

```python
# clientes/serializers.py
from rest_framework import serializers
from .models import Cliente

class ClienteSerializer(serializers.ModelSerializer):
    dataCadastro = serializers.DateTimeField(source='criado_em', read_only=True)
    dataAtualizacao = serializers.DateTimeField(source='atualizado_em', read_only=True)

    class Meta:
        model = Cliente
        fields = [
            'id', 'nome', 'cpfCnpj', 'tipoPessoa', 'telefone',
            'email', 'endereco', 'observacoes', 'status',
            'dataCadastro', 'dataAtualizacao'
        ]
        extra_kwargs = {
            'cpf_cnpj': {'source': 'cpfCnpj'},
            'tipo_pessoa': {'source': 'tipoPessoa'},
        }

    def validate_cpfCnpj(self, value):
        """Valida e limpa CPF/CNPJ"""
        import re
        cleaned = re.sub(r'[^\d]', '', value)
        if len(cleaned) not in [11, 14]:
            raise serializers.ValidationError("CPF/CNPJ inválido")
        return cleaned

    def create(self, validated_data):
        # Verificar duplicidade
        cpf_cnpj = validated_data.get('cpf_cnpj')
        if Cliente.objects.filter(cpf_cnpj=cpf_cnpj).exists():
            raise serializers.ValidationError({"cpfCnpj": "CPF/CNPJ já cadastrado"})
        return super().create(validated_data)

    def update(self, instance, validated_data):
        cpf_cnpj = validated_data.get('cpf_cnpj')
        if cpf_cnpj and cpf_cnpj != instance.cpf_cnpj:
            if Cliente.objects.filter(cpf_cnpj=cpf_cnpj).exclude(id=instance.id).exists():
                raise serializers.ValidationError({"cpfCnpj": "CPF/CNPJ já cadastrado"})
        return super().update(instance, validated_data)
```

### 3.2 ProdutoEstoque Serializer

```python
# estoque/serializers.py
from rest_framework import serializers
from .models import ProdutoEstoque

class ProdutoEstoqueSerializer(serializers.ModelSerializer):
    dataCadastro = serializers.DateTimeField(source='criado_em', read_only=True)
    dataAtualizacao = serializers.DateTimeField(source='atualizado_em', read_only=True)

    class Meta:
        model = ProdutoEstoque
        fields = [
            'id', 'codigo', 'nome', 'categoria', 'descricao',
            'quantidade', 'estoqueMinimo', 'precoCusto', 'precoVenda',
            'fornecedor', 'localizacao', 'dataCadastro', 'dataAtualizacao'
        ]
        extra_kwargs = {
            'estoque_minimo': {'source': 'estoqueMinimo'},
            'preco_custo': {'source': 'precoCusto'},
            'preco_venda': {'source': 'precoVenda'},
        }

    def create(self, validated_data):
        # Verificar código único
        codigo = validated_data.get('codigo')
        if ProdutoEstoque.objects.filter(codigo=codigo).exists():
            raise serializers.ValidationError({"codigo": "Código já existe"})
        return super().create(validated_data)

    def update(self, instance, validated_data):
        codigo = validated_data.get('codigo')
        if codigo and codigo != instance.codigo:
            if ProdutoEstoque.objects.filter(codigo=codigo).exclude(id=instance.id).exists():
                raise serializers.ValidationError({"codigo": "Código já existe"})
        return super().update(instance, validated_data)
```

### 3.3 OrdemServico Serializer

```python
# ordens/serializers.py
from rest_framework import serializers
from .models import OrdemServico
from clientes.serializers import ClienteSerializer

class OrdemServicoSerializer(serializers.ModelSerializer):
    clienteNome = serializers.CharField(source='cliente.nome', read_only=True)
    numeroOS = serializers.CharField(source='numero_os', read_only=True)
    clienteId = serializers.IntegerField(source='cliente.id', write_only=True)
    tipoAparelho = serializers.CharField(source='tipo_aparelho')
    marcaModelo = serializers.CharField(source='marca_modelo')
    imeiSerial = serializers.CharField(source='imei_serial', required=False, allow_blank=True)
    corAparelho = serializers.CharField(source='cor_aparelho', required=False, allow_blank=True)
    problemaRelatado = serializers.CharField(source='problema_relatado')
    diagnosticoTecnico = serializers.CharField(source='diagnostico_tecnico', required=False, allow_blank=True)
    prazoEstimado = serializers.IntegerField(source='prazo_estimado', default=3)
    valorOrcamento = serializers.DecimalField(source='valor_orcamento', max_digits=10, decimal_places=2, required=False, allow_null=True)
    dataCriacao = serializers.DateTimeField(source='criado_em', read_only=True)
    dataAtualizacao = serializers.DateTimeField(source='atualizado_em', read_only=True)
    prazoLimite = serializers.SerializerMethodField()

    class Meta:
        model = OrdemServico
        fields = [
            'id', 'numeroOS', 'clienteId', 'clienteNome', 'tipoAparelho', 'marcaModelo',
            'imeiSerial', 'corAparelho', 'problemaRelatado', 'diagnosticoTecnico',
            'prazoEstimado', 'valorOrcamento', 'status', 'prioridade', 'observacoes',
            'dataCriacao', 'dataAtualizacao', 'prazoLimite'
        ]

    def get_prazoLimite(self, obj):
        return obj.prazo_limite

    def create(self, validated_data):
        cliente_id = validated_data.pop('cliente')['id']
        cliente = Cliente.objects.get(id=cliente_id)
        validated_data['numero_os'] = OrdemServico.gerar_proximo_numero_os()
        validated_data['cliente'] = cliente
        return super().create(validated_data)

    def update(self, instance, validated_data):
        if 'cliente' in validated_data:
            cliente_id = validated_data.pop('cliente')['id']
            cliente = Cliente.objects.get(id=cliente_id)
            validated_data['cliente'] = cliente
        return super().update(instance, validated_data)
```

## Fase 4: Criar Views DRF

### 4.1 Cliente ViewSet

```python
# clientes/views.py
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from django.shortcuts import get_object_or_404
from .models import Cliente
from .serializers import ClienteSerializer

class ClienteViewSet(viewsets.ModelViewSet):
    queryset = Cliente.objects.all()
    serializer_class = ClienteSerializer

    def get_queryset(self):
        queryset = Cliente.objects.all()
        status_filter = self.request.query_params.get('status')
        if status_filter:
            queryset = queryset.filter(status=status_filter)
        return queryset.order_by('-criado_em')

    def create(self, request, *args, **kwargs):
        try:
            return super().create(request, *args, **kwargs)
        except serializers.ValidationError as e:
            return Response({
                "erro": "Erro de validação",
                "mensagem": str(e)
            }, status=status.HTTP_400_BAD_REQUEST)

    def update(self, request, *args, **kwargs):
        try:
            return super().update(request, *args, **kwargs)
        except serializers.ValidationError as e:
            return Response({
                "erro": "Erro de validação",
                "mensagem": str(e)
            }, status=status.HTTP_400_BAD_REQUEST)
```

### 4.2 ProdutoEstoque ViewSet

```python
# estoque/views.py
from rest_framework import viewsets, status
from rest_framework.response import Response
from django.shortcuts import get_object_or_404
from .models import ProdutoEstoque
from .serializers import ProdutoEstoqueSerializer

class ProdutoEstoqueViewSet(viewsets.ModelViewSet):
    queryset = ProdutoEstoque.objects.all()
    serializer_class = ProdutoEstoqueSerializer

    def get_queryset(self):
        queryset = ProdutoEstoque.objects.all()
        categoria = self.request.query_params.get('categoria')
        if categoria:
            queryset = queryset.filter(categoria=categoria)
        return queryset.order_by('-criado_em')

    def create(self, request, *args, **kwargs):
        try:
            return super().create(request, *args, **kwargs)
        except serializers.ValidationError as e:
            return Response({
                "erro": "Erro de validação",
                "mensagem": str(e)
            }, status=status.HTTP_400_BAD_REQUEST)
```

### 4.3 OrdemServico ViewSet

```python
# ordens/views.py
from rest_framework import viewsets, status
from rest_framework.response import Response
from django.shortcuts import get_object_or_404
from .models import OrdemServico
from .serializers import OrdemServicoSerializer
from clientes.models import Cliente

class OrdemServicoViewSet(viewsets.ModelViewSet):
    queryset = OrdemServico.objects.all()
    serializer_class = OrdemServicoSerializer

    def get_queryset(self):
        queryset = OrdemServico.objects.select_related('cliente').all()
        status_filter = self.request.query_params.get('status')
        cliente_id = self.request.query_params.get('cliente_id')
        if status_filter:
            queryset = queryset.filter(status=status_filter)
        if cliente_id:
            queryset = queryset.filter(cliente_id=cliente_id)
        return queryset.order_by('-criado_em')

    def create(self, request, *args, **kwargs):
        try:
            return super().create(request, *args, **kwargs)
        except Cliente.DoesNotExist:
            return Response({
                "erro": "Cliente não encontrado",
                "mensagem": "O cliente especificado não existe"
            }, status=status.HTTP_400_BAD_REQUEST)
        except serializers.ValidationError as e:
            return Response({
                "erro": "Erro de validação",
                "mensagem": str(e)
            }, status=status.HTTP_400_BAD_REQUEST)

    def update(self, request, *args, **kwargs):
        try:
            return super().update(request, *args, **kwargs)
        except Cliente.DoesNotExist:
            return Response({
                "erro": "Cliente não encontrado",
                "mensagem": "O cliente especificado não existe"
            }, status=status.HTTP_400_BAD_REQUEST)
        except serializers.ValidationError as e:
            return Response({
                "erro": "Erro de validação",
                "mensagem": str(e)
            }, status=status.HTTP_400_BAD_REQUEST)
```

## Fase 5: Configurar URLs

### 5.1 Clientes URLs

```python
# clientes/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import ClienteViewSet

router = DefaultRouter()
router.register(r'', ClienteViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

### 5.2 Estoque URLs

```python
# estoque/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import ProdutoEstoqueViewSet

router = DefaultRouter()
router.register(r'', ProdutoEstoqueViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

### 5.3 Ordens URLs

```python
# ordens/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import OrdemServicoViewSet

router = DefaultRouter()
router.register(r'', OrdemServicoViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
```

## Fase 6: Admin Interface

### 6.1 Registrar models no admin

```python
# clientes/admin.py
from django.contrib import admin
from .models import Cliente

@admin.register(Cliente)
class ClienteAdmin(admin.ModelAdmin):
    list_display = ['nome', 'cpf_cnpj', 'telefone', 'status', 'criado_em']
    list_filter = ['status', 'tipo_pessoa', 'criado_em']
    search_fields = ['nome', 'cpf_cnpj', 'telefone']
    readonly_fields = ['criado_em', 'atualizado_em']
    ordering = ['-criado_em']
```

```python
# estoque/admin.py
from django.contrib import admin
from .models import ProdutoEstoque

@admin.register(ProdutoEstoque)
class ProdutoEstoqueAdmin(admin.ModelAdmin):
    list_display = ['codigo', 'nome', 'categoria', 'quantidade', 'preco_venda', 'status_estoque']
    list_filter = ['categoria', 'status_estoque', 'criado_em']
    search_fields = ['codigo', 'nome', 'categoria']
    readonly_fields = ['criado_em', 'atualizado_em']
    ordering = ['-criado_em']
```

```python
# ordens/admin.py
from django.contrib import admin
from .models import OrdemServico

@admin.register(OrdemServico)
class OrdemServicoAdmin(admin.ModelAdmin):
    list_display = ['numero_os', 'cliente', 'tipo_aparelho', 'status', 'prioridade', 'criado_em']
    list_filter = ['status', 'prioridade', 'tipo_aparelho', 'criado_em']
    search_fields = ['numero_os', 'cliente__nome', 'marca_modelo']
    readonly_fields = ['criado_em', 'atualizado_em', 'numero_os']
    ordering = ['-criado_em']
    raw_id_fields = ['cliente']
```

## Fase 7: Migração de Dados

### 7.1 Criar script de migração

```python
# scripts/migrate_from_flask.py
import os
import sys
import django
from pathlib import Path

# Setup Django
BASE_DIR = Path(__file__).resolve().parent.parent
sys.path.append(str(BASE_DIR))
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'assistencia_tecnica.settings')
django.setup()

from clientes.models import Cliente
from estoque.models import ProdutoEstoque
from ordens.models import OrdemServico

def migrate_data():
    # Importar dados do Flask (adaptar conforme necessário)
    # Este é um exemplo - ajustar para sua fonte de dados

    print("Iniciando migração de dados...")

    # Migrar clientes
    clientes_data = [
        # Dados do Flask
    ]

    for data in clientes_data:
        Cliente.objects.get_or_create(
            cpf_cnpj=data['cpf_cnpj'],
            defaults=data
        )

    print(f"Migrados {Cliente.objects.count()} clientes")

    # Migrar produtos
    produtos_data = [
        # Dados do Flask
    ]

    for data in produtos_data:
        ProdutoEstoque.objects.get_or_create(
            codigo=data['codigo'],
            defaults=data
        )

    print(f"Migrados {ProdutoEstoque.objects.count()} produtos")

    # Migrar OS
    os_data = [
        # Dados do Flask
    ]

    for data in os_data:
        cliente = Cliente.objects.get(cpf_cnpj=data['cliente_cpf'])
        OrdemServico.objects.get_or_create(
            numero_os=data['numero_os'],
            defaults={
                'cliente': cliente,
                **data
            }
        )

    print(f"Migradas {OrdemServico.objects.count()} ordens de serviço")

    print("Migração concluída!")

if __name__ == '__main__':
    migrate_data()
```

## Fase 8: Executar Migrações

```bash
# Criar e executar migrações
python manage.py makemigrations
python manage.py migrate

# Criar superusuário
python manage.py createsuperuser

# Executar servidor
python manage.py runserver
```

## Fase 9: Ajustes no Frontend

### 9.1 Atualizar api.js

```javascript
// js/api.js - Atualizar base URL
const API_BASE_URL = "http://127.0.0.1:8000/api";

// Manter as funções existentes, apenas ajustar endpoints se necessário
```

### 9.2 Criar .env

```bash
# .env
SECRET_KEY=django-insecure-sua-chave-secreta-aqui
DEBUG=True
DB_NAME=assistencia_tecnica
DB_USER=root
DB_PASSWORD=sua-senha
DB_HOST=localhost
DB_PORT=3306
```

## Checklist de Migração

- [ ] Setup do projeto Django
- [ ] Migração dos models
- [ ] Criação dos serializers DRF
- [ ] Implementação das views
- [ ] Configuração das URLs
- [ ] Setup do admin
- [ ] Migração de dados
- [ ] Testes da API
- [ ] Ajustes no frontend
- [ ] Configuração de produção

## Benefícios da Migração

1. **Admin Interface**: CRUD automático via Django Admin
2. **Autenticação**: Sistema completo built-in
3. **Segurança**: Proteções CSRF, XSS, SQL Injection
4. **ORM**: Queries mais eficientes e seguras
5. **Comunidade**: Suporte extenso e atualizações
6. **DRF**: API documentation e browsable interface
7. **Migrations**: Controle de versão do banco
8. **Middleware**: Extensibilidade fácil

## Considerações Finais

- **Tempo Estimado**: 1-2 semanas para migração completa
- **Testes**: Validar todas as funcionalidades antes do go-live
- **Backup**: Manter backup dos dados originais
- **Rollback**: Ter plano de rollback se necessário
- **Documentação**: Atualizar docs conforme mudanças

A migração para Django oferece maturidade, segurança e manutenção mais fácil para o projeto.
