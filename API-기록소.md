# Item 세부사항 조회

## Request

### Method & Path

GET **http://ec2-3-34-46-173.ap-northeast-2.compute.amazonaws.com:8080/items/{hash}**

## Response

Status code: 200

```json
{
    "hash": "H26C7",
    "top_image": "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/2ad963a9f63d371826748c852a0025c3.jpg",
    "thumb_images": [
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/2ad963a9f63d371826748c852a0025c3.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/b96b02e9a956c6d5ad1e10eb14ba81e0.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/bacb0b8186371bfafbd92dbeec718e13.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/f945d8ac1dccc3f931bcaf35de5de582.jpg"
    ],
    "product_description": "제주3대해장국 맛집의 인기메뉴",
    "point": "560원",
    "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월,화,수,목,금,토] 수령 가능한 상품입니다.",
    "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료",
    "s_price": 5605,
    "n_price": 5900,
    "detail_section": [
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/1966de56cf138639d5d50d4bf2db8e72.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/3d67aabd2751620367e1d1ac3e3d7ef2.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/4a6fd1fd1116c14aa6aef5e6851ab6a9.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/7e12275d669102d0269278a7c91ab49d.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/855b42b4e80162e6930f06aa80bd1272.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/ab34ea3755f59a21662266eb62b7bc4b.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/b0a70ff59a3b5360b6246b507693c4d4.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/b3dd54082745d1188f3a6e582e7cd993.jpg",
        "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/dc772923b4a2e053f1baf68fa28a48ee.jpg"
    ]
}
```

# Category 조회

## Request

### Method & Path

GET **http://ec2-3-34-46-173.ap-northeast-2.compute.amazonaws.com:8080/categories**

### Content type

application/json

### query parameter

| Name | type | Description |
|---|---|---|
| type | string | carousel or best |

### description

캐로셀 리스트를 요청하기 위해 url에 쿼리 파라미터 type=carousel  
베스트 리스트를 요청하기 위해 url에 쿼리 파라미터 type=best

## Response

Status code: 200

```json
[
    {
        "title": "밑반찬",
        "description": "언제 먹어도 든든한 밑반찬",
        "items": [
            {
                "detail_hash": "HBBCC",
                "image": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
                "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
                "title": "[마샐미디쉬] 유자소스 연근무침 250g",
                "description": "향긋한 유자향과 아삭한 연근",
                "s_price": 6500,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H1939",
                "image": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
                "alt": "[동네부엌] 쇠고기야채장조림 200g",
                "title": "[동네부엌] 쇠고기야채장조림 200g",
                "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
                "s_price": 7400,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H8EA5",
                "image": "http://public.codesquad.kr/jk/storeapp/data/4cfd1954861ebd18b5b53e558a8e902e.jpg",
                "alt": "[소중한식사] 도라지초무침 150g",
                "title": "[소중한식사] 도라지초무침 150g",
                "description": "새콤달콤 입맛 돋우는",
                "s_price": 4000,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H602F",
                "image": "http://public.codesquad.kr/jk/storeapp/data/422befe07f7e2860b9a83a8d7049ec2e.jpg",
                "alt": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
                "title": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
                "description": "한국식 우엉조림과는 다른 진한 감칠맛",
                "s_price": 3300,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H9F0B",
                "image": "ttp://public.codesquad.kr/jk/storeapp/data/d0b5d2be962947d9534e2140d1b34b2d.jpg",
                "alt": "[빅마마의밥친구] 갈치포무침 150g",
                "title": "[빅마마의밥친구] 갈치포무침 150g",
                "description": "쉽게 접할수 없는 꼬순내가득 갈치포 무침",
                "s_price": 7000,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H0FC6",
                "image": "http://public.codesquad.kr/jk/storeapp/data/f6817349118d4c671da8dca9065649a9.jpg",
                "alt": "[마더앤찬] 명란치즈계란말이 230g",
                "title": "[마더앤찬] 명란치즈계란말이 230g",
                "description": "아이반찬으로 최고 계란말이",
                "n_price": 4300,
                "s_price": 3870,
                "delivery_type": [
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HCCFE",
                "image": "http://public.codesquad.kr/jk/storeapp/data/757878b14ee5a8d5af905c154fc38f01.jpg",
                "alt": "[옹가솜씨] 달걀곤약조림 330g",
                "title": "[옹가솜씨] 달걀곤약조림 330g",
                "description": "칼로리 부담 쭉쭉 내린",
                "s_price": 5800,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HB9C1",
                "image": "http://public.codesquad.kr/jk/storeapp/data/043cf496f07899e7515f761e29d1ffa9.jpg",
                "alt": "[너의반찬] 미소된장 고추무침 200g",
                "title": "[너의반찬] 미소된장 고추무침 200g",
                "description": "고소한 양념 때문에 손이 자꾸 가요",
                "s_price": 4500,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            }
        ]
    },
    {
        "title": "든든한 반찬",
        "description": "담기만 하면 완성되는 메인반찬",
        "items": [
            {
                "detail_hash": "HBDEF",
                "image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
                "alt": "[미노리키친] 규동 250g",
                "title": "[미노리키친] 규동 250g",
                "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
                "n_price": 7000,
                "s_price": 6300,
                "delivery_type": [
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HDF73",
                "image": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
                "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
                "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
                "description": "편식하는 아이도 좋아하는 건강한 연근조림",
                "s_price": 5500,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HF778",
                "image": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
                "alt": "[소중한식사] 골뱅이무침 195g",
                "title": "[소중한식사] 골뱅이무침 195g",
                "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
                "n_price": 7000,
                "s_price": 6300,
                "delivery_type": [
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HFB53",
                "image": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
                "alt": "[옹가솜씨] 꽁치간장조림 240g",
                "title": "[옹가솜씨] 꽁치간장조림 240g",
                "description": "[옹가솜씨] 꽁치간장조림 240g",
                "s_price": 5800,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H077F",
                "image": "http://public.codesquad.kr/jk/storeapp/data/0221110ead70dfd455e40703bbdd6252.jpg",
                "alt": "[마더앤찬] 코다리구이 320g",
                "title": "[마더앤찬] 코다리구이 320g",
                "description": "큼지막하고 살집 많은 동태 한 마리로 만든 코다리구이입니다.",
                "n_price": 7500,
                "s_price": 7125,
                "delivery_type": [
                    "론칭특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H4665",
                "image": "http://public.codesquad.kr/jk/storeapp/data/385f4106ac26f6e4fe7c640714f405a5.jpg",
                "alt": "[남도애꽃] 반건조 문어조림 120g",
                "title": "[남도애꽃] 반건조 문어조림 120g",
                "description": "씹을수록 감칠맛나는 문어살의 쫄깃함",
                "n_price": 4600,
                "s_price": 4370,
                "delivery_type": [
                    "론칭특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H1AA9",
                "image": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
                "alt": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
                "title": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
                "description": "탱글탱글한 새우와 오징어를 마늘쫑과 함께 매콤하게 볶아냈어요.",
                "n_price": 6900,
                "s_price": 6555,
                "delivery_type": [
                    "론칭특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HEDFB",
                "image": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
                "alt": "[빅마마의밥친구] 비빔오징어 150g",
                "title": "[빅마마의밥친구] 비빔오징어 150g",
                "description": "달콤한 신야초발효액이 포인트!",
                "s_price": 5000,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            }
        ]
    },
    {
        "title": "국.찌개",
        "description": "김이 모락모락 국,찌개",
        "items": [
            {
                "detail_hash": "H72C3",
                "image": "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
                "alt": "[수하동] 특곰탕 850g",
                "title": "[수하동] 특곰탕 850g",
                "description": "100% 한우양지로 끓여낸 70년전통의 서울식곰탕",
                "n_price": 15000,
                "s_price": 13500,
                "delivery_type": [
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HA6EE",
                "image": "http://public.codesquad.kr/jk/storeapp/data/c069bc32cb37727c59e1f0c2839311a0.jpg",
                "alt": "[빅마마의밥친구] 된장찌개 900g",
                "title": "[빅마마의밥친구] 된장찌개 900g",
                "description": "항아리에서 숙성시킨 집된장으로만 맛을내 짜지 않은 된장찌개",
                "s_price": 10000,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H8CD0",
                "image": "http://public.codesquad.kr/jk/storeapp/data/f31fc3f5828c27ff60e4cf89a862d31c.jpg",
                "alt": "[탐나는밥상] 동태탕 1000g",
                "title": "[탐나는밥상] 동태탕 1000g",
                "description": "칼칼한 국물이 속 풀기에 딱 좋은 동태탕",
                "s_price": 14000,
                "delivery_type": [],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HE2E9",
                "image": "http://public.codesquad.kr/jk/storeapp/data/6edbb16da52708e8533b85fbf743f882.jpg",
                "alt": "[국물닷컴] 치즈부대찌개 600g",
                "title": "[국물닷컴] 치즈부대찌개 600g",
                "description": "안주용 부대찌개와는 달라 밥말아먹기 딱 좋은",
                "n_price": 5500,
                "s_price": 4950,
                "delivery_type": [
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HAA47",
                "image": "http://public.codesquad.kr/jk/storeapp/data/892f3e7f043bfa7dbbcd58f88eecac36.jpg",
                "alt": "[집밥의완성] 스키야키 1.5kg (2~3인분)",
                "title": "[집밥의완성] 스키야키 1.5kg (2~3인분)",
                "description": "진한 풍미의 일본식 전골, 스키야키",
                "n_price": 10000,
                "s_price": 9000,
                "delivery_type": [
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H3254",
                "image": "http://public.codesquad.kr/jk/storeapp/data/ae571e13d18fd4f0f40d685d2c8fe8f1.jpg",
                "alt": "[새로미부산어묵] 프리미엄 어묵탕세트",
                "title": "[새로미부산어묵] 프리미엄 어묵탕세트",
                "description": "밀가루 0% 프리미엄 어묵에 어묵스프까지 드려요!",
                "n_price": 18000,
                "s_price": 15300,
                "delivery_type": [
                    "론칭특가",
                    "이밴트특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "H26C7",
                "image": "http://public.codesquad.kr/jk/storeapp/data/8fd330b5f5dbccbcbf4f5731e5e9e29b.jpg",
                "alt": "[모이세] 육개장 1팩(600g)",
                "title": "[모이세] 육개장 1팩(600g)",
                "description": "제주3대해장국 맛집의 인기메뉴",
                "n_price": 5900,
                "s_price": 5605,
                "delivery_type": [
                    "론칭특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            },
            {
                "detail_hash": "HFFF9",
                "image": "http://public.codesquad.kr/jk/storeapp/data/2416b58044d49f0d3a24256f8e76163b.jpg",
                "alt": "[마더앤찬] 명란감자국  630ml",
                "title": "[마더앤찬] 명란감자국  630ml",
                "description": "간간한 저염명란과 고소한 감자가 조화로운 국이에요",
                "n_price": 7000,
                "s_price": 6650,
                "delivery_type": [
                    "론칭특가"
                ],
                "badge": [
                    "새벽배송",
                    "전국택배"
                ]
            }
        ]
    }
]
```

# 편집기록

|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
| 2020-04-28 | api 기록 | 1.0 | Dingo |
