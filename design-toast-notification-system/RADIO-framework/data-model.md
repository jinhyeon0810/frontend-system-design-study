# DataModel

요구사항을 토대로 필드를 구성합니다.

상태는 실행할때 바뀌는것, 설정은 시작할때 정하고 바뀌지 않는것으로 구분합니다.

type ToastType = 'success' | 'error' | 'info' | 'warning'
type ToastPosition = 'top-right' | 'top-center' | 'top-left' | 'bottom-right' | 'bottom-center' | 'bottom-left';

type Toast = {
id: string;
type: ToastType;
title: string;
description?: string;
duration: number;
position: ToastPosition
action? : {label: string, onClick:()=>void};
dedupeKey?:string;
count:number;
createdAt:number;
shownAt?:number;
status: 'visible' | 'dismissing';
remainingAtResume: number;
resumedAt?: number
}

Store 전체 상태
type ToastState = {
visible:Toast[]; // 화면에 보이는 리스트
queue:Toast[]; // 대기중인 리스트
}

Config 설정
type ToastConfig = {
maxVisibleCount:number;
maxQueuedCount: number;
priority: Record<ToastType, number>
defaultDurations:Record<ToastType,number | null>
}
