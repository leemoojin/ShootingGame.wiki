# 주요 기능
- 폭탄 구현
- 체력 구현

## 폭탄 구현
- 현재 보유 하고 있는 폭탄의 갯수만큼 이미지 구현 

public class BombUI : MonoBehaviour
{
    public static BombUI instance;
    public GameObject[] ui_bombs;

    private void Awake()
    {
        if (instance == null)
        {
            instance = this;
        }
        else
        {
            Destroy(gameObject);
        }
    }

    public void BombCheck(int bombCount)
    {
        for (int i = 0; i < ui_bombs.Length; i++)
        {
            if (i + 1 <= bombCount)
            {
                ui_bombs[i].SetActive(true);
            }
            else
            {
                ui_bombs[i].SetActive(false);
            }
        }
    }
}

## 체력 구현
- 현재의 체력 만큼의 이미지 구현 

public class HpUI : MonoBehaviour
{
    public static HpUI instance;
    public GameObject[] ui_hp;

    private void Awake()
    {
        if (instance == null)
        {
            instance = this;
        }
        else
        {
            Destroy(gameObject);
        }
        //DontDestroyOnLoad(gameObject);
    }

    public void HpCheck(int hpCount)
    {
        for (int i = 0; i < ui_hp.Length; i++)
        {
            if (i + 1 <= hpCount)
            {
                ui_hp[i].SetActive(true);
            }
            else
            {
                ui_hp[i].SetActive(false);
            }
        }
    }
}
