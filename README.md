#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define SIZE 8

typedef enum {WHITE, BLACK} Color;

typedef struct {
    char type;  // 'P','R','N','B','Q','K' (maiúsculas = white, minúsculas = black)
} Piece;

typedef struct {
    Piece *board[SIZE][SIZE];
    Color turn;
} ChessBoard;

// Funções utilitárias
int in_bounds(int r, int c) { return r >= 0 && r < SIZE && c >= 0 && c < SIZE; }

int is_upper(char c) { return c >= 'A' && c <= 'Z'; }

Color piece_color(Piece *p) {
    if (!p) return -1;
    return is_upper(p->type) ? WHITE : BLACK;
}

// Inicializa tabuleiro
void init_board(ChessBoard *cb) {
    cb->turn = WHITE;
    memset(cb->board, 0, sizeof(cb->board));
    // Pawns
    for(int c=0;c<SIZE;c++) {
        cb->board[1][c] = malloc(sizeof(Piece)); cb->board[1][c]->type='P';
        cb->board[6][c] = malloc(sizeof(Piece)); cb->board[6][c]->type='p';
    }
    // Rooks
    cb->board[0][0] = cb->board[0][7] = malloc(sizeof(Piece)); cb->board[0][0]->type='R'; cb->board[0][7]->type='R';
    cb->board[7][0] = cb->board[7][7] = malloc(sizeof(Piece)); cb->board[7][0]->type='r'; cb->board[7][7]->type='r';
    // Knights
    cb->board[0][1] = cb->board[0][6] = malloc(sizeof(Piece)); cb->board[0][1]->type='N'; cb->board[0][6]->type='N';
    cb->board[7][1] = cb->board[7][6] = malloc(sizeof(Piece)); cb->board[7][1]->type='n'; cb->board[7][6]->type='n';
    // Bishops
    cb->board[0][2] = cb->board[0][5] = malloc(sizeof(Piece)); cb->board[0][2]->type='B'; cb->board[0][5]->type='B';
    cb->board[7][2] = cb->board[7][5] = malloc(sizeof(Piece)); cb->board[7][2]->type='b'; cb->board[7][5]->type='b';
    // Queens
    cb->board[0][3] = malloc(sizeof(Piece)); cb->board[0][3]->type='Q';
    cb->board[7][3] = malloc(sizeof(Piece)); cb->board[7][3]->type='q';
    // Kings
    cb->board[0][4] = malloc(sizeof(Piece)); cb->board[0][4]->type='K';
    cb->board[7][4] = malloc(sizeof(Piece)); cb->board[7][4]->type='k';
}

// Mostra tabuleiro
void print_board(ChessBoard *cb) {
    printf("  a b c d e f g h\n");
    for(int r=SIZE-1;r>=0;r--) {
        printf("%d ", r+1);
        for(int c=0;c<SIZE;c++) {
            if(cb->board[r][c]) printf("%c ", cb->board[r][c]->type);
            else printf(". ");
        }
        printf("%d\n", r+1);
    }
    printf("  a b c d e f g h\n");
}

// Converte notação 'a1' para índices
int square_to_index(char file, char rank, int *r, int *c) {
    if(file<'a' || file>'h' || rank<'1' || rank>'8') return 0;
    *c = file-'a';
    *r = rank-'1';
    return 1;
}

// Verifica se caminho está livre (para bispo, torre, rainha)
int path_clear(ChessBoard *cb, int r1,int c1,int r2,int c2) {
    int dr=(r2>r1)?1:(r2<r1)?-1:0;
    int dc=(c2>c1)?1:(c2<c1)?-1:0;
    int r=r1+dr, c=c1+dc;
    while(r!=r2 || c!=c2) {
        if(cb->board[r][c]) return 0;
        r+=dr; c+=dc;
    }
    return 1;
}

// Valida movimentos
int valid_move(ChessBoard *cb, int r1,int c1,int r2,int c2) {
    Piece *p = cb->board[r1][c1];
    if(!p) return 0;
    Color color = piece_color(p);
    if(color != cb->turn) return 0;
    Piece *target = cb->board[r2][c2];
    if(target && piece_color(target)==color) return 0;

    int dr=r2-r1, dc=c2-c1;
    char t = tolower(p->type);

    switch(t){
        case 'p': {
            int dir=(color==WHITE)?1:-1;
            if(dc==0 && dr==dir && !target) return 1;
            if(dc==0 && dr==2*dir && ((r1==1 && color==WHITE)||(r1==6 && color==BLACK))
               && !target && !cb->board[r1+dir][c1]) return 1;
            if(abs(dc)==1 && dr==dir && target) return 1;
            return 0;
        }
        case 'r': return (dr==0 || dc==0) && path_clear(cb,r1,c1,r2,c2);
        case 'b': return abs(dr)==abs(dc) && path_clear(cb,r1,c1,r2,c2);
        case 'q': return (abs(dr)==abs(dc) || dr==0 || dc==0) && path_clear(cb,r1,c1,r2,c2);
        case 'n': return (abs(dr)==2 && abs(dc)==1)||(abs(dr)==1 && abs(dc)==2);
        case 'k': return (abs(dr)<=1 && abs(dc)<=1);
        default: return 0;
    }
}

// Move peça
void make_move(ChessBoard *cb,int r1,int c1,int r2,int c2) {
    if(cb->board[r2][c2]) free(cb->board[r2][c2]);
    cb->board[r2][c2] = cb->board[r1][c1];
    cb->board[r1][c1] = NULL;
}

// Promoção de peão
void check_pawn_promotion(ChessBoard *cb,int r,int c) {
    Piece *p = cb->board[r][c];
    if(!p) return;
    if(tolower(p->type)=='p' && ((p->type=='P' && r==7)||(p->type=='p' && r==0))) {
        char choice;
        printf("Promoção de peão! Escolha (Q/R/B/N): ");
        scanf(" %c",&choice); choice=toupper(choice);
        if(strchr("QRBN",choice)==NULL) choice='Q';
        p->type = (piece_color(p)==WHITE)?choice:tolower(choice);
    }
}

int main() {
    ChessBoard cb;
    init_board(&cb);
    char from[3], to[3];
    while(1){
        print_board(&cb);
        printf("%s move> ", cb.turn==WHITE?"White":"Black");
        if(scanf("%2s %2s", from, to)!=2) { scanf("%*s"); continue; }

        int r1,c1,r2,c2;
        if(!square_to_index(from[0],from[1],&r1,&c1) || !square_to_index(to[0],to[1],&r2,&c2)) {
            printf("Casa inválida. Use a1..h8\n");
            continue;
        }
        if(!valid_move(&cb,r1,c1,r2,c2)) {
            printf("Movimento inválido!\n");
            continue;
        }
        make_move(&cb,r1,c1,r2,c2);
        check_pawn_promotion(&cb,r2,c2);
        cb.turn = (cb.turn==WHITE)?BLACK:WHITE;
    }
    return 0;
