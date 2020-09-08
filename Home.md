### 메서드 클래스와 메인 클래스를 나눠서 구구단 실행해보기
* 구구단 메서드 클래스
public class Gugudan {
    //            ↓반환   ←입력값(매개체)으로 계산을 하고
//                ↓반환형 ↓메서드이름
    public static  int[] calculate(int times){
        int[] result = new int[9];
        for (int i = 0; i < result.length; i++) {
            result[i] = times * (i + 1);
        }

        return  result;
    }
    public static  void print(int[] result){
        for (int i = 0; i < result.length; i++) {
            System.out.println(result[i]);
        }
    }

}
* 구구단 메인 클래스
public class GugudanMain {
    public static void main(String[] args) {
        int[] beyarv = new int[10];
        for (int i = 2; i < beyarv.length; i++) {
            int[] result = Gugudan.calculate(i);
            Gugudan.print(result);
        }
    }
}