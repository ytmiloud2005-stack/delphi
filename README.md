unit Unit1;

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls;

type
  TForm1 = class(TForm)
    lblQuestion: TLabel;
    lblScore: TLabel;
    btnStart: TButton;
    btnExit: TButton;
    btnA: TButton;
    btnB: TButton;
    btnC: TButton;
    btnD: TButton;
    ColorTimer: TTimer;
    procedure FormCreate(Sender: TObject);
    procedure btnStartClick(Sender: TObject);
    procedure btnExitClick(Sender: TObject);
    procedure btnA_Click(Sender: TObject);
    procedure btnB_Click(Sender: TObject);
    procedure btnC_Click(Sender: TObject);
    procedure btnD_Click(Sender: TObject);
    procedure ColorTimerTimer(Sender: TObject);
  private
    score, currentQuestion: Integer;
    defaultColor: TColor;

    // مصفوفة الأسئلة والإجابات
    questions: array of string;
    optionsA, optionsB, optionsC, optionsD: array of string;
    correctOption: array of Char;

    procedure ShowQuestion;
    procedure CheckAnswer(choice: Char);
  public
  end;

var
  Form1: TForm1;

implementation

{$R *.dfm}

//---------------------------------------------

procedure TForm1.FormCreate(Sender: TObject);
begin
  defaultColor := Form1.Color;

  btnA.Enabled := False;
  btnB.Enabled := False;
  btnC.Enabled := False;
  btnD.Enabled := False;

  // 🔹 إعداد الأسئلة (يمكنك التعديل والإضافة بحرية)
  SetLength(questions, 4);
  SetLength(optionsA, 4);
  SetLength(optionsB, 4);
  SetLength(optionsC, 4);
  SetLength(optionsD, 4);
  SetLength(correctOption, 4);

  questions[0] := 'ما هي عاصمة فرنسا؟';
  optionsA[0] := 'باريس';
  optionsB[0] := 'مدريد';
  optionsC[0] := 'روما';
  optionsD[0] := 'برلين';
  correctOption[0] := 'A';

  questions[1] := 'كم تساوي 5 × 6 ؟';
  optionsA[1] := '11';
  optionsB[1] := '30';
  optionsC[1] := '56';
  optionsD[1] := '25';
  correctOption[1] := 'B';

  questions[2] := 'من هو مؤسس شركة مايكروسوفت؟';
  optionsA[2] := 'ستيف جوبز';
  optionsB[2] := 'إيلون ماسك';
  optionsC[2] := 'بيل غيتس';
  optionsD[2] := 'مارك زوكربيرغ';
  correctOption[2] := 'C';

  questions[3] := 'أطول نهر في العالم هو؟';
  optionsA[3] := 'النيل';
  optionsB[3] := 'الأمازون';
  optionsC[3] := 'اليانغتسي';
  optionsD[3] := 'الدانوب';
  correctOption[3] := 'B';

  score := 0;
end;

//---------------------------------------------

procedure TForm1.btnStartClick(Sender: TObject);
begin
  currentQuestion := 0;
  score := 0;
  lblScore.Caption := 'النقاط: 0';
  btnA.Enabled := True;
  btnB.Enabled := True;
  btnC.Enabled := True;
  btnD.Enabled := True;
  ShowQuestion;
end;

//---------------------------------------------

procedure TForm1.ShowQuestion;
begin
  if currentQuestion < Length(questions) then
  begin
    lblQuestion.Caption := questions[currentQuestion];
    btnA.Caption := 'A) ' + optionsA[currentQuestion];
    btnB.Caption := 'B) ' + optionsB[currentQuestion];
    btnC.Caption := 'C) ' + optionsC[currentQuestion];
    btnD.Caption := 'D) ' + optionsD[currentQuestion];
  end
  else
  begin
    lblQuestion.Caption := '🎉 انتهت اللعبة! مجموع نقاطك: ' + IntToStr(score);
    btnA.Enabled := False;
    btnB.Enabled := False;
    btnC.Enabled := False;
    btnD.Enabled := False;
  end;
end;

//---------------------------------------------

procedure TForm1.CheckAnswer(choice: Char);
begin
  if currentQuestion >= Length(questions) then Exit;

  if choice = correctOption[currentQuestion] then
  begin
    score := score + 1;
    lblScore.Caption := 'النقاط: ' + IntToStr(score);
    Form1.Color := clLime;
  end
  else
    Form1.Color := clRed;

  ColorTimer.Enabled := True;
  Inc(currentQuestion);
  ShowQuestion;
end;

//---------------------------------------------

procedure TForm1.btnA_Click(Sender: TObject);
begin
  CheckAnswer('A');
end;

procedure TForm1.btnB_Click(Sender: TObject);
begin
  CheckAnswer('B');
end;

procedure TForm1.btnC_Click(Sender: TObject);
begin
  CheckAnswer('C');
end;

procedure TForm1.btnD_Click(Sender: TObject);
begin
  CheckAnswer('D');
end;

//---------------------------------------------

procedure TForm1.btnExitClick(Sender: TObject);
begin
  Close;
end;

procedure TForm1.ColorTimerTimer(Sender: TObject);
begin
  Form1.Color := defaultColor;
  ColorTimer.Enabled := False;
end;

end.
