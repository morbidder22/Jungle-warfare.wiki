Public/JungleWarfareCharacter.h
cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "Components/StaticMeshComponent.h"
#include "Sound/SoundBase.h"
#include "JungleWarfareCharacter.generated.h"

UCLASS()
class JUNGLEWARFARE_API AJungleWarfareCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AJungleWarfareCharacter();

protected:
    virtual void BeginPlay() override;
    virtual float TakeDamage(float DamageAmount, struct FDamageEvent const& DamageEvent, class AController* EventInstigator, AActor* DamageCauser) override;

public:
    virtual void Tick(float DeltaTime) override;
    virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;

    void MoveForward(float Value);
    void MoveRight(float Value);
    void StartSprint();
    void StopSprint();
    void StartCrouch();
    void StopCrouch();
    void IssueCommand(const FString& Command);
    void TauntAI();
    void OfferSurrender();
    void InducePanic();
    void EncourageRecovery();
    void FireWeapon();

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
    class USpringArmComponent* SpringArm;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
    class UCameraComponent* Camera;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Components")
    class UStaticMeshComponent* WeaponMesh;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat")
    float MaxHealth = 100.f;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Combat")
    float CurrentHealth;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat")
    float FireRate = 0.2f;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Audio")
    class USoundBase* EncouragementSound;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Audio")
    class USoundBase* FireSound;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Audio")
    class USoundBase* HitSound;

private:
    float WalkSpeed = 400.f;
    float SprintSpeed = 800.f;
    float CrouchSpeed = 200.f;
    float Stamina = 100.f;
    float MaxStamina = 100.f;
    bool bIsInMud = false;
    float FireCooldown = 0.f;
};
/Private/JungleWarfareCharacter.cpp
cpp
#include "JungleWarfareCharacter.h"
#include "GameFramework/SpringArmComponent.h"
#include "Camera/CameraComponent.h"
#include "Components/StaticMeshComponent.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Kismet/GameplayStatics.h"
#include "JungleWarfareAIController.h"
#include "DrawDebugHelpers.h"
#include "Animation/AnimInstance.h"

AJungleWarfareCharacter::AJungleWarfareCharacter()
{
    PrimaryActorTick.bCanEverTick = true;
    GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
    GetCharacterMovement()->NavAgentProps.bCanCrouch = true;

    SpringArm = CreateDefaultSubobject<USpringArmComponent>(TEXT("SpringArm"));
    SpringArm->SetupAttachment(RootComponent);
    SpringArm->TargetArmLength = 300.f;
    SpringArm->bUsePawnControlRotation = true;

    Camera = CreateDefaultSubobject<UCameraComponent>(TEXT("Camera"));
    Camera->SetupAttachment(SpringArm);

    WeaponMesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("WeaponMesh"));
    WeaponMesh->SetupAttachment(GetMesh(), TEXT("hand_r"));

    CurrentHealth = MaxHealth;
}

void AJungleWarfareCharacter::BeginPlay()
{
    Super::BeginPlay();
}

void AJungleWarfareCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    if (GetCharacterMovement()->MaxWalkSpeed == SprintSpeed)
    {
        Stamina -= DeltaTime * 10.f;
        if (Stamina <= 0.f) StopSprint();
    }
    else if (Stamina < MaxStamina)
    {
        Stamina += DeltaTime * 5.f;
    }
    Stamina = FMath::Clamp(Stamina, 0.f, MaxStamina);

    GetCharacterMovement()->MaxWalkSpeed = bIsInMud ? WalkSpeed * 0.5f : (bIsCrouched ? CrouchSpeed : (GetCharacterMovement()->MaxWalkSpeed == SprintSpeed ? SprintSpeed : WalkSpeed));

    if (FireCooldown > 0.f) FireCooldown -= DeltaTime;
}

void AJungleWarfareCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);
    PlayerInputComponent->BindAxis("MoveForward", this, &AJungleWarfareCharacter::MoveForward);
    PlayerInputComponent->BindAxis("MoveRight", this, &AJungleWarfareCharacter::MoveRight);
    PlayerInputComponent->BindAction("Sprint", IE_Pressed, this, &AJungleWarfareCharacter::StartSprint);
    PlayerInputComponent->BindAction("Sprint", IE_Released, this, &AJungleWarfareCharacter::StopSprint);
    PlayerInputComponent->BindAction("Crouch", IE_Pressed, this, &AJungleWarfareCharacter::StartCrouch);
    PlayerInputComponent->BindAction("Crouch", IE_Released, this, &AJungleWarfareCharacter::StopCrouch);
    PlayerInputComponent->BindAction("Taunt", IE_Pressed, this, &AJungleWarfareCharacter::TauntAI);
    PlayerInputComponent->BindAction("Surrender", IE_Pressed, this, &AJungleWarfareCharacter::OfferSurrender);
    PlayerInputComponent->BindAction("Panic", IE_Pressed, this, &AJungleWarfareCharacter::InducePanic);
    PlayerInputComponent->BindAction("EncourageRecovery", IE_Pressed, this, &AJungleWarfareCharacter::EncourageRecovery);
    PlayerInputComponent->BindAction("Fire", IE_Pressed, this, &AJungleWarfareCharacter::FireWeapon);

    PlayerInputComponent->BindAxis("Turn", this, &APawn::AddControllerYawInput);
    PlayerInputComponent->BindAxis("LookUp", this, &APawn::AddControllerPitchInput);
}

float AJungleWarfareCharacter::TakeDamage(float DamageAmount, struct FDamageEvent const& DamageEvent, AController* EventInstigator, AActor* DamageCauser)
{
    CurrentHealth -= DamageAmount;
    UE_LOG(LogTemp, Warning, TEXT("Player took %f damage, health now %f"), DamageAmount, CurrentHealth);
    if (HitSound) UGameplayStatics::PlaySoundAtLocation(this, HitSound, GetActorLocation());
    if (CurrentHealth <= 0.f)
    {
        if (UAnimInstance* AnimInstance = GetMesh()->GetAnimInstance())
        {
            AnimInstance->Montage_Play(GetMesh()->GetAnimInstance()->GetCurrentActiveMontage(), 1.f);
        }
        SetActorEnableCollision(false);
        GetCharacterMovement()->DisableMovement();
        UE_LOG(LogTemp, Warning, TEXT("Player died!"));
    }
    return DamageAmount;
}

void AJungleWarfareCharacter::MoveForward(float Value)
{
    if (Value != 0.f && CurrentHealth > 0.f) AddMovementInput(GetActorForwardVector(), Value);
}

void AJungleWarfareCharacter::MoveRight(float Value)
{
    if (Value != 0.f && CurrentHealth > 0.f) AddMovementInput(GetActorRightVector(), Value);
}

void AJungleWarfareCharacter::StartSprint()
{
    if (Stamina > 0.f && !bIsCrouched && CurrentHealth > 0.f) GetCharacterMovement()->MaxWalkSpeed = SprintSpeed;
}

void AJungleWarfareCharacter::StopSprint()
{
    GetCharacterMovement()->MaxWalkSpeed = bIsCrouched ? CrouchSpeed : WalkSpeed;
}

void AJungleWarfareCharacter::StartCrouch()
{
    if (CurrentHealth > 0.f)
    {
        Crouch();
        GetCharacterMovement()->MaxWalkSpeed = CrouchSpeed;
    }
}

void AJungleWarfareCharacter::StopCrouch()
{
    if (CurrentHealth > 0.f)
    {
        UnCrouch();
        GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
    }
}

void AJungleWarfareCharacter::IssueCommand(const FString& Command)
{
    if (CurrentHealth > 0.f) UE_LOG(LogTemp, Warning, TEXT("Player issued command: %s"), *Command);
}

void AJungleWarfareCharacter::TauntAI()
{
    if (CurrentHealth <= 0.f) return;
    UE_LOG(LogTemp, Warning, TEXT("Player taunts AI!"));
    TArray<AActor*> AIActors;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), AJungleWarfareAIController::StaticClass(), AIActors);
    for (AActor* AIActor : AIActors)
    {
        if (AJungleWarfareAIController* AIController = Cast<AJungleWarfareAIController>(AIActor))
        {
            AIController->AIRespondToTaunt();
        }
    }
}

void AJungleWarfareCharacter::OfferSurrender()
{
    if (CurrentHealth <= 0.f) return;
    UE_LOG(LogTemp, Warning, TEXT("Player offers surrender to AI!"));
    TArray<AActor*> AIActors;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), AJungleWarfareAIController::StaticClass(), AIActors);
    for (AActor* AIActor : AIActors)
    {
        if (AJungleWarfareAIController* AIController = Cast<AJungleWarfareAIController>(AIActor))
        {
            AIController->AISurrender();
        }
    }
}

void AJungleWarfareCharacter::InducePanic()
{
    if (CurrentHealth <= 0.f) return;
    UE_LOG(LogTemp, Warning, TEXT("Player induces panic in AI!"));
    TArray<AActor*> AIActors;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), AJungleWarfareAIController::StaticClass(), AIActors);
    for (AActor* AIActor : AIActors)
    {
        if (AJungleWarfareAIController* AIController = Cast<AJungleWarfareAIController>(AIActor))
        {
            AIController->EnterPanicState();
        }
    }
}

void AJungleWarfareCharacter::EncourageRecovery()
{
    if (CurrentHealth <= 0.f) return;
    UE_LOG(LogTemp, Warning, TEXT("Player encourages AI to recover!"));
    if (EncouragementSound) UGameplayStatics::PlaySoundAtLocation(this, EncouragementSound, GetActorLocation());
    TArray<AActor*> AIActors;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), AJungleWarfareAIController::StaticClass(), AIActors);
    for (AActor* AIActor : AIActors)
    {
        if (AJungleWarfareAIController* AIController = Cast<AJungleWarfareAIController>(AIActor))
        {
            AIController->RecoverFromPanic();
            AIController->RecoverFromTrauma();
        }
    }
}

void AJungleWarfareCharacter::FireWeapon()
{
    if (FireCooldown > 0.f || CurrentHealth <= 0.f) return;
    FireCooldown = FireRate;

    if (FireSound) UGameplayStatics::PlaySoundAtLocation(this, FireSound, GetActorLocation());
    if (UAnimInstance* AnimInstance = GetMesh()->GetAnimInstance())
    {
        AnimInstance->Montage_Play(GetMesh()->GetAnimInstance()->GetCurrentActiveMontage(), 1.f);
    }

    FVector Start = Camera->GetComponentLocation();
    FVector Forward = Camera->GetForwardVector();
    FVector End = Start + Forward * 10000.f;

    FHitResult Hit;
    FCollisionQueryParams Params;
    Params.AddIgnoredActor(this);

    if (GetWorld()->LineTraceSingleByChannel(Hit, Start, End, ECC_Visibility, Params))
    {
        UE_LOG(LogTemp, Warning, TEXT("Player fired and hit: %s"), *Hit.GetActor()->GetName());
        DrawDebugLine(GetWorld(), Start, Hit.Location, FColor::Red, false, 1.f);
        if (AActor* HitActor = Hit.GetActor())
        {
            UGameplayStatics::ApplyDamage(HitActor, 20.f, GetController(), this, UDamageType::StaticClass());
        }
    }
    else
    {
        DrawDebugLine(GetWorld(), Start, End, FColor::Red, false, 1.f);
    }
}
/Public/JungleWarfareAIController.h
cpp
#pragma once

#include "CoreMinimal.h"
#include "AIController.h"
#include "Perception/AIPerceptionComponent.h"
#include "Perception/AISenseConfig_Sight.h"
#include "Perception/AISenseConfig_Hearing.h"
#include "Components/StaticMeshComponent.h"
#include "Sound/SoundBase.h"
#include "JungleWarfareAIController.generated.h"

UENUM(BlueprintType)
enum class EAIState : uint8
{
    Patrol,
    Search,
    Chase,
    Attack
};

UENUM(BlueprintType)
enum class EAIDifficulty : uint8
{
    Easy,
    Normal,
    Hard
};

UCLASS()
class JUNGLEWARFARE_API AJungleWarfareAIController : public AAIController
{
    GENERATED_BODY()

public:
    AJungleWarfareAIController();

protected:
    virtual void BeginPlay() override;
    virtual float TakeDamage(float DamageAmount, struct FDamageEvent const& DamageEvent, class AController* EventInstigator, AActor* DamageCauser) override;

public:
    virtual void Tick(float DeltaTime) override;

    void AIRespondToTaunt();
    void AISurrender();
    void EnterPanicState();
    void EnterTraumatizedState();
    void RecoverFromPanic();
    void RecoverFromTrauma();

private:
    void Patrol();
    void SearchForPlayer();
    void ChasePlayer();
    void AttackPlayer();
    void OnTargetPerceived(AActor* Actor, FAIStimulus Stimulus);

    UPROPERTY(VisibleAnywhere, Category = "AI")
    EAIState CurrentState = EAIState::Patrol;

    UPROPERTY(EditAnywhere, Category = "AI")
    EAIDifficulty AIDifficulty = EAIDifficulty::Normal;

    UPROPERTY(VisibleAnywhere, Category = "Components")
    UAIPerceptionComponent* AIPerceptionComponent;

    UPROPERTY(VisibleAnywhere, Category = "Components")
    UAISenseConfig_Sight* SightConfig;

    UPROPERTY(VisibleAnywhere, Category = "Components")
    UAISenseConfig_Hearing* HearingConfig;

    UPROPERTY(VisibleAnywhere, Category = "Components")
    class UStaticMeshComponent* WeaponMesh;

    UPROPERTY(EditAnywhere, Category = "Combat")
    float MaxHealth = 100.f;

    UPROPERTY(VisibleAnywhere, Category = "Combat")
    float CurrentHealth;

    UPROPERTY(EditAnywhere, Category = "Combat")
    float FireRate = 0.5f;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Audio")
    class USoundBase* FireSound;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Audio")
    class USoundBase* HitSound;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Audio")
    class USoundBase* SurrenderSound;

    APawn* PlayerPawn;
    bool bCanSurrender = true;
    bool bIsPanicked = false;
    bool bIsTraumatized = false;
    FTimerHandle RecoveryTimer;
    float FireCooldown = 0.f;
};
/Private/JungleWarfareAIController.cpp
cpp
#include "JungleWarfareAIController.h"
#include "Kismet/GameplayStatics.h"
#include "NavigationSystem.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Components/StaticMeshComponent.h"
#include "TimerManager.h"
#include "DrawDebugHelpers.h"
#include "Animation/AnimInstance.h"

AJungleWarfareAIController::AJungleWarfareAIController()
{
    AIPerceptionComponent = CreateDefaultSubobject<UAIPerceptionComponent>(TEXT("AIPerception"));
    SightConfig = CreateDefaultSubobject<UAISenseConfig_Sight>(TEXT("SightConfig"));
    HearingConfig = CreateDefaultSubobject<UAISenseConfig_Hearing>(TEXT("HearingConfig"));

    SightConfig->SightRadius = 500.f;
    SightConfig->LoseSightRadius = 600.f;
    SightConfig->PeripheralVisionAngleDegrees = 90.f;
    HearingConfig->HearingRange = 1000.f;

    AIPerceptionComponent->ConfigureSense(*SightConfig);
    AIPerceptionComponent->ConfigureSense(*HearingConfig);
    AIPerceptionComponent->OnTargetPerceptionUpdated.AddDynamic(this, &AJungleWarfareAIController::OnTargetPerceived);

    WeaponMesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("WeaponMesh"));
    WeaponMesh->SetupAttachment(GetPawn() ? GetPawn()->GetRootComponent() : nullptr, TEXT("hand_r"));

    CurrentHealth = MaxHealth;
}

void AJungleWarfareAIController::BeginPlay()
{
    Super::BeginPlay();
    PlayerPawn = UGameplayStatics::GetPlayerPawn(GetWorld(), 0);
    if (GetPawn()) WeaponMesh->AttachToComponent(GetPawn()->GetMesh(), FAttachmentTransformRules::SnapToTargetNotIncludingScale, TEXT("hand_r"));
    Patrol();
}

void AJungleWarfareAIController::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    if (bIsPanicked || bIsTraumatized || CurrentHealth <= 0.f) return;
    if (FireCooldown > 0.f) FireCooldown -= DeltaTime;

    switch (CurrentState)
    {
    case EAIState::Patrol:
        Patrol();
        break;
    case EAIState::Search:
        SearchForPlayer();
        break;
    case EAIState::Chase:
        ChasePlayer();
        break;
    case EAIState::Attack:
        AttackPlayer();
        break;
    }
}

float AJungleWarfareAIController::TakeDamage(float DamageAmount, struct FDamageEvent const& DamageEvent, AController* EventInstigator, AActor* DamageCauser)
{
    CurrentHealth -= DamageAmount;
    UE_LOG(LogTemp, Warning, TEXT("AI took %f damage, health now %f"), DamageAmount, CurrentHealth);
    if (HitSound) UGameplayStatics::PlaySoundAtLocation(this, HitSound, GetPawn()->GetActorLocation());
    if (CurrentHealth <= 0.f)
    {
        if (UAnimInstance* AnimInstance = GetPawn()->GetMesh()->GetAnimInstance())
        {
            AnimInstance->Montage_Play(AnimInstance->GetCurrentActiveMontage(), 1.f);
        }
        GetPawn()->SetActorEnableCollision(false);
        GetCharacterMovement()->DisableMovement();
        UE_LOG(LogTemp, Warning, TEXT("AI died!"));
        Destroy();
    }
    return DamageAmount;
}

void AJungleWarfareAIController::Patrol()
{
    if (!GetPawn()) return;
    FVector RandomLocation;
    if (UNavigationSystemV1::GetRandomPointInNavigableRadius(GetWorld()->GetNavigationSystem(), GetPawn()->GetActorLocation(), 1000.f, RandomLocation))
    {
        MoveToLocation(RandomLocation);
    }
}

void AJungleWarfareAIController::SearchForPlayer()
{
    if (PlayerPawn)
    {
        MoveToLocation(PlayerPawn->GetActorLocation() + PlayerPawn->GetLastMovementInputVector() * 100.f);
    }
}

void AJungleWarfareAIController::ChasePlayer()
{
    if (PlayerPawn)
    {
        MoveToActor(PlayerPawn, 100.f);
        if (FVector::Dist(GetPawn()->GetActorLocation(), PlayerPawn->GetActorLocation()) < 150.f)
        {
            CurrentState = EAIState::Attack;
        }
    }
}

void AJungleWarfareAIController::AttackPlayer()
{
    if (!PlayerPawn || FVector::Dist(GetPawn()->GetActorLocation(), PlayerPawn->GetActorLocation()) > 150.f || CurrentHealth <= 0.f)
    {
        CurrentState = EAIState::Chase;
        return;
    }

    StopMovement();
    if (FireCooldown <= 0.f)
    {
        FireCooldown = FireRate;
        if (FireSound) UGameplayStatics::PlaySoundAtLocation(this, FireSound, GetPawn()->GetActorLocation());
        if (UAnimInstance* AnimInstance = GetPawn()->GetMesh()->GetAnimInstance())
        {
            AnimInstance->Montage_Play(AnimInstance->GetCurrentActiveMontage(), 1.f);
        }

        FVector Start = GetPawn()->GetActorLocation() + FVector(0.f, 0.f, 50.f);
        FVector End = PlayerPawn->GetActorLocation() + FVector(0.f, 0.f, 50.f);

        FHitResult Hit;
        FCollisionQueryParams Params;
        Params.AddIgnoredActor(GetPawn());

        if (GetWorld()->LineTraceSingleByChannel(Hit, Start, End, ECC_Visibility, Params))
        {
            UE_LOG(LogTemp, Warning, TEXT("AI fired and hit: %s"), *Hit.GetActor()->GetName());
            DrawDebugLine(GetWorld(), Start, Hit.Location, FColor::Green, false, 1.f);
            if (AActor* HitActor = Hit.GetActor())
            {
                UGameplayStatics::ApplyDamage(HitActor, 15.f, this, GetPawn(), UDamageType::StaticClass());
            }
        }
        else
        {
            DrawDebugLine(GetWorld(), Start, End, FColor::Green, false, 1.f);
        }
    }
}

void AJungleWarfareAIController::OnTargetPerceived(AActor* Actor, FAIStimulus Stimulus)
{
    if (Actor == PlayerPawn && Stimulus.WasSuccessfullySensed())
    {
        CurrentState = EAIState::Chase;
    }
    else if (CurrentState != EAIState::Patrol)
    {
        CurrentState = EAIState::Search;
    }
}

void AJungleWarfareAIController::AIRespondToTaunt()
{
    if (CurrentHealth <= 0.f) return;
    UE_LOG(LogTemp, Warning, TEXT("AI responds to taunt!"));
    if (FMath::RandBool()) CurrentState = EAIState::Chase;
}

void AJungleWarfareAIController::AISurrender()
{
    if (bCanSurrender && FMath::RandRange(0.f, 1.f) < 0.4f && CurrentHealth > 0.f)
    {
        UE_LOG(LogTemp, Warning, TEXT("AI surrenders!"));
        if (SurrenderSound) UGameplayStatics::PlaySoundAtLocation(this, SurrenderSound, GetPawn()->GetActorLocation());
        StopMovement();
        bCanSurrender = false;
        if (UAnimInstance* AnimInstance = GetPawn()->GetMesh()->GetAnimInstance())
        {
            AnimInstance->Montage_Play(AnimInstance->GetCurrentActiveMontage(), 1.f);
        }
    }
}

void AJungleWarfareAIController::EnterPanicState()
{
    if (!bIsPanicked && CurrentHealth > 0.f)
    {
        UE_LOG(LogTemp, Warning, TEXT("AI enters panic state!"));
        bIsPanicked = true;
        StopMoveme