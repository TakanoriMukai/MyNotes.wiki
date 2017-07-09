## やりたいこと
ファイルの直接編集を防止するためにファイルを読み取り不能な形式に暗号化して保存したい。
※バイナリ形式でシリアライズすれば良いという案は置いておいて…。

## 共通鍵暗号化方式
共通鍵暗号化方式という方法で暗号化する。
パスワードを元に暗号キーを生成し、暗号化、復号化を行う。
もちろんパスワードが分からなければ復号不可となる。

【参考】
https://dobon.net/vb/dotnet/string/encryptfile.html

## サンプル
…というかほぼ参考のコピペ。。
実用を考えると入力を未暗号化ファイルではなく暗号化で書き出し予定のデータ（データクラス）
とする必要がありそう。
→この辺参考になるか？
https://social.msdn.microsoft.com/Forums/vstudio/ja-JP/4fb1e972-c19b-4bbd-b828-82cb783c13e8?forum=csharpgeneralja
```c#
        /// <summary>
        /// パスワードから共有キーと初期化ベクタを生成する
        /// </summary>
        /// <param name="password">基になるパスワード</param>
        /// <param name="keySize">共有キーのサイズ（ビット）</param>
        /// <param name="key">作成された共有キー</param>
        /// <param name="blockSize">初期化ベクタのサイズ（ビット）</param>
        /// <param name="iv">作成された初期化ベクタ</param>
        private static void GenerateKeyFromPassword(string password,
            int keySize, out byte[] key, int blockSize, out byte[] iv)
        {
            //パスワードから共有キーと初期化ベクタを作成する
            //saltを決める
            byte[] salt = Encoding.UTF8.GetBytes("saltは必ず8バイト以上");
            //Rfc2898DeriveBytesオブジェクトを作成する
            var deriveBytes = new Rfc2898DeriveBytes(password, salt);

            //反復処理回数を指定する デフォルトで1000回
            deriveBytes.IterationCount = 1000;

            //共有キーと初期化ベクタを生成する
            key = deriveBytes.GetBytes(keySize / 8);
            iv = deriveBytes.GetBytes(blockSize / 8);
        }

        /// <summary>
        /// ファイルを暗号化する
        /// </summary>
        /// <param name="sourceFile">暗号化するファイルパス</param>
        /// <param name="destFile">暗号化されたデータを保存するファイルパス</param>
        /// <param name="password">暗号化に使用するパスワード</param>
        public static void EncryptFile(
            string sourceFile, string destFile, string password)
        {
            // ラインダール暗号化 鍵、ブロック長に指定がなければAESでもOK
            var rijndael = new RijndaelManaged();

            //パスワードから共有キーと初期化ベクタを作成
            byte[] key, iv;
            GenerateKeyFromPassword(password, rijndael.KeySize, out key, rijndael.BlockSize, out iv);
            rijndael.Key = key;
            rijndael.IV = iv;

            // 暗号化ファイル出力用Stream
            using (var outFs = new FileStream(destFile, FileMode.Create, FileAccess.Write))
            // 対象暗号化オブジェクト生成（create symmetric encryptor object）
            using (var encryptor = rijndael.CreateEncryptor())
            // 暗号化データの書き出しStream
            using (var cryptStrm = new CryptoStream(outFs, encryptor, CryptoStreamMode.Write))
            // 入力ストリーム
            using (var inFs = new FileStream(sourceFile, FileMode.Open, FileAccess.Read))
            {
                byte[] bs = new byte[1024];
                int readLen;
                while ((readLen = inFs.Read(bs, 0, bs.Length)) > 0)
                {
                    cryptStrm.Write(bs, 0, readLen);
                }
            }
        }

        /// <summary>
        /// ファイルを復号化する
        /// </summary>
        /// <param name="sourceFile">復号化対象のファイルパス</param>
        /// <param name="destFile">保存先ファイルパス</param>
        /// <param name="password">パスワード</param>
        public static void DecryptFile(string sourceFile, string destFile, string password)
        {
            var rijndael = new RijndaelManaged();

            //パスワードから共有キーと初期化ベクタを作成
            byte[] key, iv;
            GenerateKeyFromPassword(password, rijndael.KeySize, out key, rijndael.BlockSize, out iv);
            rijndael.Key = key;
            rijndael.IV = iv;

            using (var inFs = new FileStream(sourceFile, FileMode.Open, FileAccess.Read))
            using (var decryptor = rijndael.CreateDecryptor())
            using (var cryptStrm = new CryptoStream(inFs, decryptor, CryptoStreamMode.Read))
            using (var outFs = new FileStream(destFile, FileMode.Create, FileAccess.Write))
            {
                byte[] bs = new byte[1024];
                int readLen;
                while ((readLen = cryptStrm.Read(bs, 0, bs.Length)) > 0)
                {
                    outFs.Write(bs, 0, readLen);
                }
            }
        }
```
