### SplineActor로 AI 동선을 에디터에서 손쉽게 배치

AI의 이동 동선을 코드나 데이터가 아닌, **레벨 에디터에서 직접 배치할 수 있도록 SplineActor 기반 경로 시스템**을 설계했습니다.

- 기획자가 에디터에서 Spline을 직접 배치
- 곡선, 분기, 우회 경로를 자유롭게 구성
- 경로 수정 시 코드 수정 없이 즉시 반영 가능

<img width="1909" height="1066" alt="image" src="https://github.com/user-attachments/assets/ebdd84db-565b-4a16-99df-6015d4d9e1db" />

---

### 확장 과정에서 드러난 문제

Spline 기반 경로 설계는 매우 편리했지만, **AI가 사용할 SplinePath를 선택하는 과정**에서 문제가 드러났습니다.

AI가 감지가 된 위치 기준 모든 Spline Point를 순회하며 가장 가까운 경로를 탐색 하는 과정에서 맵이 커지고 Spline Path와 AI 수가 늘어나자 **탐색 비용이 증가**하였습니다. 이를 해결하기 위해 **Quadtree기반**으로 공간탐색을 하였습니다.

### Quadtree 기반 SplinePath 탐색 구조

모든 Spline Point를 공간 기준으로 **Quadtree에 등록**하고, AI는 자신의 위치를 기준으로 **가까운 공간 영역부터 단계적으로 탐색**하도록 변경했습니다.

- **코드 더보기**
    
    ```jsx
    class QuadTreeNode
    {
    public:
        FVector2D Origin;
        float HalfSize;
        int32 Depth;
    
        FVector2D StoredPosition;
        ASplineActor* StoredActor = nullptr;
    
        TUniquePtr<QuadTreeNode> Children[4];
    
        QuadTreeNode() {}
        QuadTreeNode(FVector2D InOrigin, float InHalfSize, int32 InDepth);
    
        void Insert(const FVector2D& Position, ASplineActor* Actor);
        ASplineActor* QueryNearest(const FVector2D& Point, float& OutDistSq) const;
    };
    ```
    
    ```jsx
    UCLASS()
    class NEW_THEPHANTOMTWINS_API ASplineActorManager : public AActor
    {
    	GENERATED_BODY()
    	
    public:	
    	ASplineActorManager();
    
        UFUNCTION(BlueprintCallable, Category = "Spline")
        static ASplineActorManager* Get(UWorld* World);
    
        virtual void BeginPlay() override;
        virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;
    
        void RegisterSpline(const FVector2D& Location, ASplineActor* SplineActor);
    
        ASplineActor* FindNearestSpline(const FVector2D& WorldLocation) const;
    
    protected:
        UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Initialize")
        float QuadTreeSize = 12000.f;
    
    private:
        TUniquePtr<QuadTreeNode> RootNode;
    private:
        static ASplineActorManager* SingletonInstance;
    };
    
    ```
    

경로 수와 AI 수가 증가해도 **탐색 비용 증가를 완화**할 수 있었습니다.