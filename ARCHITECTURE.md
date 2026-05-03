# AtlasHome - Architecture Technique Flutter

## 📁 Structure de Dossiers (Clean Architecture + MVVM)

```
lib/
├── core/                          # Couche commune et utilitaires
│   ├── constants/                 # Constantes globales (API URLs, clés, etc.)
│   ├── errors/                    # Classes d'erreurs personnalisées
│   │   ├── exceptions.dart
│   │   └── failures.dart
│   ├── network/                   # Configuration réseau
│   │   ├── api_client.dart        # HTTP client (Dio/HttpClient)
│   │   ├── network_info.dart      # Vérification connectivité
│   │   └── api_endpoints.dart     # Endpoints API
│   └── utils/                     # Utilitaires (validators, formatters, etc.)
│
├── data/                          # Couche Data (Implémentation)
│   ├── datasources/
│   │   ├── local/                 # Sources de données locales (SQLite)
│   │   │   ├── database_helper.dart
│   │   │   ├── meal_local_datasource.dart
│   │   │   ├── order_local_datasource.dart
│   │   │   └── user_local_datasource.dart
│   │   └── remote/                # Sources de données distantes (API REST)
│   │       ├── auth_remote_datasource.dart
│   │       ├── meal_remote_datasource.dart
│   │       ├── order_remote_datasource.dart
│   │       └── review_remote_datasource.dart
│   ├── models/                    # Modèles de données (sérialisation JSON)
│   │   ├── user_model.dart
│   │   ├── meal_model.dart
│   │   ├── order_model.dart
│   │   └── review_model.dart
│   └── repositories_impl/         # Implémentations des repositories
│       ├── auth_repository_impl.dart
│       ├── meal_repository_impl.dart
│       ├── order_repository_impl.dart
│       └── review_repository_impl.dart
│
├── domain/                        # Couche Domaine (Métier)
│   ├── entities/                  # Entités métier (pures, sans dépendances)
│   │   ├── user.dart
│   │   ├── meal.dart
│   │   ├── order.dart
│   │   └── review.dart
│   ├── repositories/              # Interfaces/Contrats des repositories
│   │   ├── auth_repository.dart
│   │   ├── meal_repository.dart
│   │   ├── order_repository.dart
│   │   └── review_repository.dart
│   └── usecases/                  # Cas d'utilisation (logique métier)
│       ├── auth/
│       │   ├── login_usecase.dart
│       │   ├── register_usecase.dart
│       │   ├── logout_usecase.dart
│       │   └── get_current_user_usecase.dart
│       ├── meal/
│       │   ├── get_meals_usecase.dart
│       │   ├── get_meal_by_id_usecase.dart
│       │   └── create_meal_usecase.dart
│       ├── order/
│       │   ├── create_order_usecase.dart
│       │   ├── get_orders_usecase.dart
│       │   ├── update_order_status_usecase.dart
│       │   └── track_order_usecase.dart
│       └── review/
│           ├── create_review_usecase.dart
│           └── get_reviews_usecase.dart
│
└── presentation/                  # Couche Présentation (MVVM)
    ├── providers/                 # ViewModels (Riverpod/Provider)
    │   ├── auth_provider.dart
    │   ├── meal_provider.dart
    │   ├── order_provider.dart
    │   └── review_provider.dart
    ├── screens/                   # Écrans/Vues
    │   ├── auth/
    │   │   ├── splash_screen.dart
    │   │   ├── onboarding_screen.dart
    │   │   ├── login_screen.dart
    │   │   ├── register_screen.dart
    │   │   └── otp_verification_screen.dart
    │   ├── client/
    │   │   ├── home_screen.dart
    │   │   ├── meal_detail_screen.dart
    │   │   ├── cart_screen.dart
    │   │   ├── order_tracking_screen.dart
    │   │   └── profile_screen.dart
    │   ├── cook/
    │   │   ├── dashboard_screen.dart
    │   │   ├── add_meal_screen.dart
    │   │   ├── edit_meal_screen.dart
    │   │   └── sales_history_screen.dart
    │   └── delivery/
    │       ├── deliveries_list_screen.dart
    │       ├── map_screen.dart
    │       └── delivery_validation_screen.dart
    └── widgets/                   # Widgets réutilisables
        ├── custom_button.dart
        ├── meal_card.dart
        ├── order_status_indicator.dart
        └── loading_overlay.dart
```

## 🏗️ Principes Architecturaux

### 1. **Séparation stricte des couches**
- **Domain** : Ne dépend d'aucune autre couche. Contient la logique métier pure.
- **Data** : Implémente les interfaces du domaine. Gère API et base de données locale.
- **Presentation** : Utilise les usecases du domaine via les ViewModels.

### 2. **Inversion de dépendance**
- Le domaine définit des interfaces (`Repository`)
- La data implémente ces interfaces
- Injection de dépendances via Riverpod/Provider

### 3. **Modèles vs Entités**
- **Entities** (domain/) : Objets métier purs, sans sérialisation JSON
- **Models** (data/) : Extensions des entities avec sérialisation/désérialisation

---

## 📦 Modélisation des Données

### 1. **User (Utilisateur)**

```dart
// domain/entities/user.dart
enum UserRole { client, cook, delivery }

class User extends Equatable {
  final String id;
  final String email;
  final String phone;
  final String? firstName;
  final String? lastName;
  final UserRole role;
  final String? avatarUrl;
  final DateTime createdAt;
  final bool isVerified;

  const User({
    required this.id,
    required this.email,
    required this.phone,
    this.firstName,
    this.lastName,
    required this.role,
    this.avatarUrl,
    required this.createdAt,
    required this.isVerified,
  });

  @override
  List<Object?> get props => [id, email, phone, role];
}
```

```dart
// data/models/user_model.dart
class UserModel extends User {
  const UserModel({
    required super.id,
    required super.email,
    required super.phone,
    super.firstName,
    super.lastName,
    required super.role,
    super.avatarUrl,
    required super.createdAt,
    required super.isVerified,
  });

  factory UserModel.fromJson(Map<String, dynamic> json) {
    return UserModel(
      id: json['id'] ?? '',
      email: json['email'] ?? '',
      phone: json['phone'] ?? '',
      firstName: json['first_name'],
      lastName: json['last_name'],
      role: UserRole.values.firstWhere(
        (e) => e.name == json['role'],
        orElse: () => UserRole.client,
      ),
      avatarUrl: json['avatar_url'],
      createdAt: DateTime.parse(json['created_at']),
      isVerified: json['is_verified'] ?? false,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'email': email,
      'phone': phone,
      'first_name': firstName,
      'last_name': lastName,
      'role': role.name,
      'avatar_url': avatarUrl,
      'created_at': createdAt.toIso8601String(),
      'is_verified': isVerified,
    };
  }

  UserModel copyWith({
    String? id,
    String? email,
    String? phone,
    String? firstName,
    String? lastName,
    UserRole? role,
    String? avatarUrl,
    DateTime? createdAt,
    bool? isVerified,
  }) {
    return UserModel(
      id: id ?? this.id,
      email: email ?? this.email,
      phone: phone ?? this.phone,
      firstName: firstName ?? this.firstName,
      lastName: lastName ?? this.lastName,
      role: role ?? this.role,
      avatarUrl: avatarUrl ?? this.avatarUrl,
      createdAt: createdAt ?? this.createdAt,
      isVerified: isVerified ?? this.isVerified,
    );
  }
}
```

### 2. **Meal (Plat)**

```dart
// domain/entities/meal.dart
class Meal extends Equatable {
  final String id;
  final String cookId;
  final String title;
  final String description;
  final double price;
  final String imageUrl;
  final String category;
  final int preparationTime; // en minutes
  final int servings;
  final List<String> ingredients;
  final List<String> allergens;
  final bool isAvailable;
  final DateTime createdAt;
  final DateTime updatedAt;

  const Meal({
    required this.id,
    required this.cookId,
    required this.title,
    required this.description,
    required this.price,
    required this.imageUrl,
    required this.category,
    required this.preparationTime,
    required this.servings,
    required this.ingredients,
    required this.allergens,
    required this.isAvailable,
    required this.createdAt,
    required this.updatedAt,
  });

  @override
  List<Object?> get props => [id, cookId, title, price, isAvailable];
}
```

```dart
// data/models/meal_model.dart
class MealModel extends Meal {
  const MealModel({
    required super.id,
    required super.cookId,
    required super.title,
    required super.description,
    required super.price,
    required super.imageUrl,
    required super.category,
    required super.preparationTime,
    required super.servings,
    required super.ingredients,
    required super.allergens,
    required super.isAvailable,
    required super.createdAt,
    required super.updatedAt,
  });

  factory MealModel.fromJson(Map<String, dynamic> json) {
    return MealModel(
      id: json['id'] ?? '',
      cookId: json['cook_id'] ?? '',
      title: json['title'] ?? '',
      description: json['description'] ?? '',
      price: (json['price'] ?? 0).toDouble(),
      imageUrl: json['image_url'] ?? '',
      category: json['category'] ?? '',
      preparationTime: json['preparation_time'] ?? 0,
      servings: json['servings'] ?? 1,
      ingredients: List<String>.from(json['ingredients'] ?? []),
      allergens: List<String>.from(json['allergens'] ?? []),
      isAvailable: json['is_available'] ?? true,
      createdAt: DateTime.parse(json['created_at']),
      updatedAt: DateTime.parse(json['updated_at']),
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'cook_id': cookId,
      'title': title,
      'description': description,
      'price': price,
      'image_url': imageUrl,
      'category': category,
      'preparation_time': preparationTime,
      'servings': servings,
      'ingredients': ingredients,
      'allergens': allergens,
      'is_available': isAvailable,
      'created_at': createdAt.toIso8601String(),
      'updated_at': updatedAt.toIso8601String(),
    };
  }

  MealModel copyWith({
    String? id,
    String? cookId,
    String? title,
    String? description,
    double? price,
    String? imageUrl,
    String? category,
    int? preparationTime,
    int? servings,
    List<String>? ingredients,
    List<String>? allergens,
    bool? isAvailable,
    DateTime? createdAt,
    DateTime? updatedAt,
  }) {
    return MealModel(
      id: id ?? this.id,
      cookId: cookId ?? this.cookId,
      title: title ?? this.title,
      description: description ?? this.description,
      price: price ?? this.price,
      imageUrl: imageUrl ?? this.imageUrl,
      category: category ?? this.category,
      preparationTime: preparationTime ?? this.preparationTime,
      servings: servings ?? this.servings,
      ingredients: ingredients ?? this.ingredients,
      allergens: allergens ?? this.allergens,
      isAvailable: isAvailable ?? this.isAvailable,
      createdAt: createdAt ?? this.createdAt,
      updatedAt: updatedAt ?? this.updatedAt,
    );
  }
}
```

### 3. **Order (Commande)**

```dart
// domain/entities/order.dart
enum OrderStatus {
  pending,      // En attente de validation
  confirmed,    // Validée par la cuisinière
  preparing,    // En préparation
  ready,        // Prête à être livrée
  pickedUp,     // Prise en charge par le livreur
  inDelivery,   // En cours de livraison
  delivered,    // Livrée
  cancelled,    // Annulée
}

enum PaymentMethod { cash, card, mobileMoney }

class Order extends Equatable {
  final String id;
  final String clientId;
  final String? cookId;
  final String? deliveryId;
  final List<OrderItem> items;
  final double totalAmount;
  final OrderStatus status;
  final PaymentMethod paymentMethod;
  final String? deliveryAddress;
  final double? deliveryLatitude;
  final double? deliveryLongitude;
  final String? specialInstructions;
  final DateTime createdAt;
  final DateTime? estimatedDeliveryTime;
  final DateTime? deliveredAt;

  const Order({
    required this.id,
    required this.clientId,
    this.cookId,
    this.deliveryId,
    required this.items,
    required this.totalAmount,
    required this.status,
    required this.paymentMethod,
    this.deliveryAddress,
    this.deliveryLatitude,
    this.deliveryLongitude,
    this.specialInstructions,
    required this.createdAt,
    this.estimatedDeliveryTime,
    this.deliveredAt,
  });

  @override
  List<Object?> get props => [id, clientId, status, totalAmount];
}

class OrderItem extends Equatable {
  final String mealId;
  final String mealTitle;
  final int quantity;
  final double unitPrice;
  final double totalPrice;

  const OrderItem({
    required this.mealId,
    required this.mealTitle,
    required this.quantity,
    required this.unitPrice,
    required this.totalPrice,
  });

  @override
  List<Object?> get props => [mealId, quantity, unitPrice];
}
```

```dart
// data/models/order_model.dart
class OrderModel extends Order {
  const OrderModel({
    required super.id,
    required super.clientId,
    super.cookId,
    super.deliveryId,
    required super.items,
    required super.totalAmount,
    required super.status,
    required super.paymentMethod,
    super.deliveryAddress,
    super.deliveryLatitude,
    super.deliveryLongitude,
    super.specialInstructions,
    required super.createdAt,
    super.estimatedDeliveryTime,
    super.deliveredAt,
  });

  factory OrderModel.fromJson(Map<String, dynamic> json) {
    return OrderModel(
      id: json['id'] ?? '',
      clientId: json['client_id'] ?? '',
      cookId: json['cook_id'],
      deliveryId: json['delivery_id'],
      items: (json['items'] as List<dynamic>)
          .map((item) => OrderItemModel.fromJson(item))
          .toList(),
      totalAmount: (json['total_amount'] ?? 0).toDouble(),
      status: OrderStatus.values.firstWhere(
        (e) => e.name == json['status'],
        orElse: () => OrderStatus.pending,
      ),
      paymentMethod: PaymentMethod.values.firstWhere(
        (e) => e.name == json['payment_method'],
        orElse: () => PaymentMethod.cash,
      ),
      deliveryAddress: json['delivery_address'],
      deliveryLatitude: json['delivery_latitude']?.toDouble(),
      deliveryLongitude: json['delivery_longitude']?.toDouble(),
      specialInstructions: json['special_instructions'],
      createdAt: DateTime.parse(json['created_at']),
      estimatedDeliveryTime: json['estimated_delivery_time'] != null
          ? DateTime.parse(json['estimated_delivery_time'])
          : null,
      deliveredAt: json['delivered_at'] != null
          ? DateTime.parse(json['delivered_at'])
          : null,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'client_id': clientId,
      'cook_id': cookId,
      'delivery_id': deliveryId,
      'items': items.map((item) => (item as OrderItemModel).toJson()).toList(),
      'total_amount': totalAmount,
      'status': status.name,
      'payment_method': paymentMethod.name,
      'delivery_address': deliveryAddress,
      'delivery_latitude': deliveryLatitude,
      'delivery_longitude': deliveryLongitude,
      'special_instructions': specialInstructions,
      'created_at': createdAt.toIso8601String(),
      'estimated_delivery_time': estimatedDeliveryTime?.toIso8601String(),
      'delivered_at': deliveredAt?.toIso8601String(),
    };
  }
}

class OrderItemModel extends OrderItem {
  const OrderItemModel({
    required super.mealId,
    required super.mealTitle,
    required super.quantity,
    required super.unitPrice,
    required super.totalPrice,
  });

  factory OrderItemModel.fromJson(Map<String, dynamic> json) {
    return OrderItemModel(
      mealId: json['meal_id'] ?? '',
      mealTitle: json['meal_title'] ?? '',
      quantity: json['quantity'] ?? 1,
      unitPrice: (json['unit_price'] ?? 0).toDouble(),
      totalPrice: (json['total_price'] ?? 0).toDouble(),
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'meal_id': mealId,
      'meal_title': mealTitle,
      'quantity': quantity,
      'unit_price': unitPrice,
      'total_price': totalPrice,
    };
  }
}
```

### 4. **Review (Avis)**

```dart
// domain/entities/review.dart
class Review extends Equatable {
  final String id;
  final String orderId;
  final String clientId;
  final String? cookId;
  final String? deliveryId;
  final int rating; // 1-5
  final String? comment;
  final DateTime createdAt;

  const Review({
    required this.id,
    required this.orderId,
    required this.clientId,
    this.cookId,
    this.deliveryId,
    required this.rating,
    this.comment,
    required this.createdAt,
  });

  @override
  List<Object?> get props => [id, orderId, rating];
}
```

```dart
// data/models/review_model.dart
class ReviewModel extends Review {
  const ReviewModel({
    required super.id,
    required super.orderId,
    required super.clientId,
    super.cookId,
    super.deliveryId,
    required super.rating,
    super.comment,
    required super.createdAt,
  });

  factory ReviewModel.fromJson(Map<String, dynamic> json) {
    return ReviewModel(
      id: json['id'] ?? '',
      orderId: json['order_id'] ?? '',
      clientId: json['client_id'] ?? '',
      cookId: json['cook_id'],
      deliveryId: json['delivery_id'],
      rating: json['rating'] ?? 5,
      comment: json['comment'],
      createdAt: DateTime.parse(json['created_at']),
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'order_id': orderId,
      'client_id': clientId,
      'cook_id': cookId,
      'delivery_id': deliveryId,
      'rating': rating,
      'comment': comment,
      'created_at': createdAt.toIso8601String(),
    };
  }
}
```

---

## 🔐 AuthRepository - Gestion de Session Multi-Rôles

```dart
// domain/repositories/auth_repository.dart
abstract class AuthRepository {
  Future<Either<Failure, User>> login({
    required String email,
    required String password,
  });

  Future<Either<Failure, User>> register({
    required String email,
    required String password,
    required String phone,
    required UserRole role,
    String? firstName,
    String? lastName,
  });

  Future<Either<Failure, bool>> verifyOTP({
    required String phone,
    required String code,
  });

  Future<Either<Failure, bool>> logout();

  Future<Either<Failure, User?>> getCurrentUser();

  Stream<User?> get authStateChanges;
}
```

```dart
// data/repositories_impl/auth_repository_impl.dart
class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource remoteDataSource;
  final AuthLocalDataSource localDataSource;
  final NetworkInfo networkInfo;

  AuthRepositoryImpl({
    required this.remoteDataSource,
    required this.localDataSource,
    required this.networkInfo,
  });

  @override
  Future<Either<Failure, User>> login({
    required String email,
    required String password,
  }) async {
    try {
      // Tenter la connexion API
      if (await networkInfo.isConnected) {
        final userModel = await remoteDataSource.login(
          email: email,
          password: password,
        );
        
        // Sauvegarder en local
        await localDataSource.cacheUser(userModel);
        await localDataSource.saveAuthToken(userModel.token);
        
        return Right(userModel);
      } else {
        // Mode hors-ligne : vérifier si utilisateur déjà connecté
        final cachedUser = await localDataSource.getCachedUser();
        if (cachedUser != null && cachedUser.email == email) {
          return Right(cachedUser);
        }
        return Left(OfflineFailure());
      }
    } on ServerException catch (e) {
      return Left(ServerFailure(e.message));
    } on CacheException catch (e) {
      return Left(CacheFailure(e.message));
    }
  }

  @override
  Future<Either<Failure, User?>> getCurrentUser() async {
    try {
      // Priorité au cache local pour rapidité
      final cachedUser = await localDataSource.getCachedUser();
      
      // Si connecté et réseau disponible, rafraîchir depuis l'API
      if (cachedUser != null && await networkInfo.isConnected) {
        try {
          final freshUser = await remoteDataSource.getCurrentUser();
          await localDataSource.cacheUser(freshUser);
          return Right(freshUser);
        } catch (_) {
          // Si échec API, retourner le cache
          return Right(cachedUser);
        }
      }
      
      return Right(cachedUser);
    } catch (e) {
      return Left(CacheFailure(e.toString()));
    }
  }

  @override
  Stream<User?> get authStateChanges {
    return localDataSource.authStateChanges;
  }
}
```

### Redirection Dynamique selon le Rôle

```dart
// presentation/providers/auth_provider.dart
class AuthNotifier extends StateNotifier<AuthState> {
  final AuthRepository authRepository;
  final GetCurrentUserUseCase getCurrentUserUseCase;

  AuthNotifier({
    required this.authRepository,
    required this.getCurrentUserUseCase,
  }) : super(AuthInitial()) {
    _initializeAuth();
  }

  Future<void> _initializeAuth() async {
    emit(AuthLoading());
    
    final result = await getCurrentUserUseCase.call();
    
    result.fold(
      (failure) => emit(AuthUnauthenticated()),
      (user) {
        if (user == null) {
          emit(AuthUnauthenticated());
        } else {
          emit(AuthAuthenticated(user));
        }
      },
    );
  }

  Future<void> login(String email, String password) async {
    emit(AuthLoading());
    
    final result = await authRepository.login(
      email: email,
      password: password,
    );
    
    result.fold(
      (failure) => emit(AuthError(failure.message)),
      (user) {
        emit(AuthAuthenticated(user));
        // La navigation sera gérée par le widget qui écoute ce provider
      },
    );
  }

  Future<void> logout() async {
    await authRepository.logout();
    emit(AuthUnauthenticated());
  }
}

// States
sealed class AuthState extends Equatable {
  @override
  List<Object?> get props => [];
}

class AuthInitial extends AuthState {}
class AuthLoading extends AuthState {}
class AuthAuthenticated extends AuthState {
  final User user;
  AuthAuthenticated(this.user);
  
  @override
  List<Object?> get props => [user];
}
class AuthUnauthenticated extends AuthState {}
class AuthError extends AuthState {
  final String message;
  AuthError(this.message);
  
  @override
  List<Object?> get props => [message];
}
```

```dart
// Widget de navigation principale
class AppNavigator extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final authState = ref.watch(authProvider);
    
    return authState.when(
      loading: () => const SplashScreen(),
      error: (error, _) => const LoginScreen(),
      data: (state) {
        if (state is AuthUnauthenticated || state is AuthInitial) {
          return const OnboardingScreen();
        } else if (state is AuthAuthenticated) {
          // Redirection dynamique selon le rôle
          switch (state.user.role) {
            case UserRole.client:
              return const ClientHomeScreen();
            case UserRole.cook:
              return const CookDashboardScreen();
            case UserRole.delivery:
              return const DeliveryListScreen();
          }
        }
        return const LoginScreen();
      },
    );
  }
}
```

---

## 📱 Liste Complète des Écrans & ViewModels

### 🔐 Module Authentification

| Écran | ViewModel | Responsabilités |
|-------|-----------|-----------------|
| **SplashScreen** | `SplashViewModel` | Vérifier l'état de session, charger les préférences, rediriger vers onboarding ou home |
| **OnboardingScreen** | `OnboardingViewModel` | Afficher les slides d'introduction, sauvegarder le statut "déjà vu" |
| **LoginScreen** | `LoginViewModel` | Gérer le formulaire login, valider les inputs, appeler le cas d'utilisation login |
| **RegisterScreen** | `RegisterViewModel` | Gérer l'inscription multi-rôles, validation des champs, sélection du rôle |
| **OTPVerificationScreen** | `OTPViewModel` | Gérer la saisie du code OTP, timer de renvoi, vérification du code |

### 👤 Module Client

| Écran | ViewModel | Responsabilités |
|-------|-----------|-----------------|
| **ClientHomeScreen** | `HomeViewModel` | Charger les plats disponibles, gérer les filtres (catégorie, prix), recherche |
| **MealDetailScreen** | `MealDetailViewModel` | Afficher détails du plat, gérer l'ajout au panier, afficher les avis |
| **CartScreen** | `CartViewModel` | Gérer le panier (ajouter, modifier quantité, supprimer), calcul du total |
| **CheckoutScreen** | `CheckoutViewModel` | Saisie adresse, sélection mode paiement, instructions spéciales |
| **OrderTrackingScreen** | `TrackingViewModel` | Suivi en temps réel de la commande, affichage carte, statut de livraison |
| **ProfileScreen** | `ProfileViewModel` | Gestion profil, historique commandes, paramètres, déconnexion |
| **OrdersHistoryScreen** | `OrdersHistoryViewModel` | Liste des commandes passées, filtrage par statut, re-commander |
| **ReviewsScreen** | `ReviewsViewModel` | Lister ses avis, créer un nouvel avis après livraison |

### 👩‍🍳 Module Cuisinière

| Écran | ViewModel | Responsabilités |
|-------|-----------|-----------------|
| **CookDashboardScreen** | `CookDashboardViewModel` | Vue d'ensemble (commandes en cours, revenus), notifications |
| **OrdersQueueScreen** | `OrdersQueueViewModel` | Liste des commandes à traiter, accepter/refuser, changer statut |
| **AddMealScreen** | `AddMealViewModel` | Formulaire d'ajout de plat, upload photo, gestion ingrédients/allergènes |
| **EditMealScreen** | `EditMealViewModel` | Modification d'un plat existant, toggle disponibilité |
| **MenuManagementScreen** | `MenuViewModel` | Gestion du menu complet, activation/désactivation en masse |
| **SalesHistoryScreen** | `SalesHistoryViewModel` | Historique des ventes, statistiques (CA, plats populaires), export |
| **EarningsScreen** | `EarningsViewModel` | Tableau de bord financier, solde, demandes de retrait |

### 🚴 Module Livreur

| Écran | ViewModel | Responsabilités |
|-------|-----------|-----------------|
| **DeliveryListScreen** | `DeliveryListViewModel` | Liste des livraisons disponibles/assignées, filtrage par zone |
| **MapScreen** | `MapViewModel` | Affichage carte Google Maps, optimisation trajet, navigation GPS |
| **DeliveryDetailScreen** | `DeliveryDetailViewModel` | Détails de la livraison (adresse, client, ordre), contact |
| **DeliveryValidationScreen** | `DeliveryValidationViewModel` | Validation de livraison (signature, code, photo), confirmation |
| **DeliveryHistoryScreen** | `DeliveryHistoryViewModel` | Historique des livraisons, gains, statistiques |
| **AvailabilityScreen** | `AvailabilityViewModel` | Toggle disponibilité (en ligne/hors ligne), planning |

---

## 🔄 Stratégie de Synchronisation MySQL ↔ SQLite

### Architecture de Sync

```dart
// core/network/sync_manager.dart
class SyncManager {
  final DatabaseHelper dbHelper;
  final ApiClient apiClient;
  final NetworkInfo networkInfo;
  
  // File d'attente des opérations hors-ligne
  final Queue<SyncOperation> _pendingOperations = Queue();
  
  /// Pattern Repository avec fallback offline
  Future<List<Meal>> getMeals() async {
    if (await networkInfo.isConnected) {
      try {
        // 1. Tenter de récupérer depuis l'API
        final meals = await apiClient.get<List<MealModel>>('/meals');
        
        // 2. Mettre à jour le cache SQLite
        await dbHelper.saveMeals(meals);
        
        // 3. Retourner les données fraîches
        return meals;
      } on DioException catch (e) {
        if (e.response?.statusCode == 401) {
          throw UnauthorizedException();
        }
        // 4. Fallback sur le cache en cas d'erreur réseau
        final cachedMeals = await dbHelper.getMeals();
        if (cachedMeals.isNotEmpty) {
          _queueSyncRequest(); // Demander une sync différée
          return cachedMeals;
        }
        rethrow;
      }
    } else {
      // Mode hors-ligne forcé
      final cachedMeals = await dbHelper.getMeals();
      if (cachedMeals.isEmpty) {
        throw OfflineFailure();
      }
      return cachedMeals;
    }
  }
  
  /// File d'attente pour les écritures hors-ligne
  Future<void> createOrder(Order order) async {
    if (await networkInfo.isConnected) {
      try {
        final createdOrder = await apiClient.post<OrderModel>('/orders', order);
        await dbHelper.saveOrder(createdOrder);
        return createdOrder;
      } on DioException {
        // Échec API : stocker en attente
        await _queueOperation(SyncOperation(
          type: OperationType.create,
          entityType: 'order',
          data: order.toJson(),
          timestamp: DateTime.now(),
        ));
        // Stocker localement en statut "pending"
        await dbHelper.saveOrder(order.copyWith(status: OrderStatus.pending));
        return order;
      }
    } else {
      // Hors-ligne : stocker directement en attente
      await _queueOperation(SyncOperation(
        type: OperationType.create,
        entityType: 'order',
        data: order.toJson(),
        timestamp: DateTime.now(),
      ));
      await dbHelper.saveOrder(order.copyWith(status: OrderStatus.pending));
      return order;
    }
  }
  
  /// Synchronisation automatique lors du retour en ligne
  Future<void> syncPendingOperations() async {
    if (!await networkInfo.isConnected) return;
    
    while (_pendingOperations.isNotEmpty) {
      final operation = _pendingOperations.removeFirst();
      
      try {
        await _executeOperation(operation);
        await dbHelper.removeSyncOperation(operation.id);
      } catch (e) {
        // Réessayer plus tard
        _pendingOperations.addFirst(operation);
        break;
      }
    }
  }
  
  void _queueSyncRequest() {
    // Planifier une sync dans les 30 secondes
    Timer(const Duration(seconds: 30), syncPendingOperations);
  }
}

enum OperationType { create, update, delete }

class SyncOperation {
  final String id;
  final OperationType type;
  final String entityType;
  final Map<String, dynamic> data;
  final DateTime timestamp;
  
  SyncOperation({
    required this.type,
    required this.entityType,
    required this.data,
    required this.timestamp,
  }) : id = UniqueKey().toString();
}
```

### Politiques de Sync

```dart
// core/network/sync_policies.dart
class SyncPolicy {
  /// Stratégie : Cache-First avec background refresh
  static const Duration staleWhileRevalidate = Duration(minutes: 5);
  
  /// Intervalle de sync automatique
  static const Duration autoSyncInterval = Duration(minutes: 15);
  
  /// Nombre max de tentatives avant échec définitif
  static const int maxRetryAttempts = 3;
  
  /// Délai entre les tentatives (exponential backoff)
  static Duration getRetryDelay(int attempt) {
    return Duration(seconds: pow(2, attempt).toInt() * 5);
  }
}
```

### Implémentation SQLite (sqflite)

```dart
// data/datasources/local/database_helper.dart
class DatabaseHelper {
  static final DatabaseHelper instance = DatabaseHelper._init();
  static Database? _database;
  
  DatabaseHelper._init();
  
  Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await _initDB('atlashome.db');
    return _database!;
  }
  
  Future<Database> _initDB(String filePath) async {
    final dbPath = await getDatabasesPath();
    final path = join(dbPath, filePath);
    
    return await openDatabase(
      path,
      version: 1,
      onCreate: _createDB,
    );
  }
  
  Future<void> _createDB(Database db, int version) async {
    // Table users
    await db.execute('''
      CREATE TABLE users (
        id TEXT PRIMARY KEY,
        email TEXT NOT NULL,
        phone TEXT NOT NULL,
        first_name TEXT,
        last_name TEXT,
        role TEXT NOT NULL,
        avatar_url TEXT,
        created_at TEXT NOT NULL,
        is_verified INTEGER NOT NULL
      )
    ''');
    
    // Table meals
    await db.execute('''
      CREATE TABLE meals (
        id TEXT PRIMARY KEY,
        cook_id TEXT NOT NULL,
        title TEXT NOT NULL,
        description TEXT NOT NULL,
        price REAL NOT NULL,
        image_url TEXT,
        category TEXT,
        preparation_time INTEGER,
        servings INTEGER,
        ingredients TEXT,
        allergens TEXT,
        is_available INTEGER NOT NULL,
        created_at TEXT NOT NULL,
        updated_at TEXT NOT NULL,
        FOREIGN KEY (cook_id) REFERENCES users(id)
      )
    ''');
    
    // Table orders
    await db.execute('''
      CREATE TABLE orders (
        id TEXT PRIMARY KEY,
        client_id TEXT NOT NULL,
        cook_id TEXT,
        delivery_id TEXT,
        total_amount REAL NOT NULL,
        status TEXT NOT NULL,
        payment_method TEXT NOT NULL,
        delivery_address TEXT,
        delivery_latitude REAL,
        delivery_longitude REAL,
        special_instructions TEXT,
        created_at TEXT NOT NULL,
        estimated_delivery_time TEXT,
        delivered_at TEXT,
        sync_pending INTEGER DEFAULT 0,
        FOREIGN KEY (client_id) REFERENCES users(id)
      )
    ''');
    
    // Table order_items
    await db.execute('''
      CREATE TABLE order_items (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        order_id TEXT NOT NULL,
        meal_id TEXT NOT NULL,
        meal_title TEXT NOT NULL,
        quantity INTEGER NOT NULL,
        unit_price REAL NOT NULL,
        total_price REAL NOT NULL,
        FOREIGN KEY (order_id) REFERENCES orders(id)
      )
    ''');
    
    // Table reviews
    await db.execute('''
      CREATE TABLE reviews (
        id TEXT PRIMARY KEY,
        order_id TEXT NOT NULL,
        client_id TEXT NOT NULL,
        cook_id TEXT,
        delivery_id TEXT,
        rating INTEGER NOT NULL,
        comment TEXT,
        created_at TEXT NOT NULL,
        FOREIGN KEY (order_id) REFERENCES orders(id)
      )
    ''');
    
    // Table sync_queue
    await db.execute('''
      CREATE TABLE sync_queue (
        id TEXT PRIMARY KEY,
        operation_type TEXT NOT NULL,
        entity_type TEXT NOT NULL,
        data TEXT NOT NULL,
        timestamp TEXT NOT NULL,
        retry_count INTEGER DEFAULT 0
      )
    ''');
  }
  
  // CRUD Operations pour Meals
  Future<List<MealModel>> getMeals() async {
    final db = await database;
    final result = await db.query('meals', orderBy: 'created_at DESC');
    return result.map((json) => MealModel.fromJson(json)).toList();
  }
  
  Future<void> saveMeals(List<MealModel> meals) async {
    final db = await database;
    final batch = db.batch();
    
    for (final meal in meals) {
      batch.insert(
        'meals',
        meal.toJson(),
        conflictAlgorithm: ConflictAlgorithm.replace,
      );
    }
    
    await batch.commit();
  }
  
  // Gestion de la file de sync
  Future<void> queueSyncOperation(SyncOperation operation) async {
    final db = await database;
    await db.insert('sync_queue', {
      'id': operation.id,
      'operation_type': operation.type.name,
      'entity_type': operation.entityType,
      'data': jsonEncode(operation.data),
      'timestamp': operation.timestamp.toIso8601String(),
      'retry_count': 0,
    });
  }
  
  Future<List<SyncOperation>> getPendingSyncOperations() async {
    final db = await database;
    final result = await db.query('sync_queue', orderBy: 'timestamp ASC');
    
    return result.map((row) {
      return SyncOperation(
        type: OperationType.values.firstWhere((e) => e.name == row['operation_type']),
        entityType: row['entity_type'] as String,
        data: jsonDecode(row['data'] as String) as Map<String, dynamic>,
        timestamp: DateTime.parse(row['timestamp'] as String),
      );
    }).toList();
  }
}
```

---

## 📦 Dependencies recommandées (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.4.9
  riverpod_annotation: ^2.3.3
  
  # Database
  sqflite: ^2.3.0
  path: ^1.8.3
  path_provider: ^2.1.1
  
  # Network
  dio: ^5.4.0
  connectivity_plus: ^5.0.2
  
  # Functional Programming
  dartz: ^0.10.1
  
  # Utilities
  equatable: ^2.0.5
  json_annotation: ^4.8.1
  intl: ^0.18.1
  
  # Maps (pour livreurs)
  google_maps_flutter: ^2.5.0
  geolocator: ^10.1.0
  
  # Image handling
  image_picker: ^1.0.5
  cached_network_image: ^3.3.0
  
  # Local Storage
  shared_preferences: ^2.2.2
  
  # Secure Storage (tokens)
  flutter_secure_storage: ^9.0.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.1
  build_runner: ^2.4.7
  json_serializable: ^6.7.1
  riverpod_generator: ^2.3.9
```

---

## 🎯 Points Clés pour le Contexte Marocain

1. **Mode Hors-ligne Robuste** : Privilégier le cache-first pour une expérience fluide même avec connexion instable
2. **Paiement Cash par défaut** : Prévoir `PaymentMethod.cash` comme option principale
3. **Adresses non structurées** : Permettre la saisie libre d'adresse + pin sur carte
4. **SMS OTP** : Intégrer un service SMS local (ex: Twilio ou provider marocain)
5. **Multilingue** : Prévoir l'internationalisation (Français/Arabe)

Cette architecture est prête à être implémentée. Chaque couche est testable indépendamment et respecte les principes SOLID.
