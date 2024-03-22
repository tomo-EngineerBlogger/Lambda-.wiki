import boto3

def lambda_handler(event, context):
    # AWS Backupクライアントの作成
    backup_client = boto3.client('backup')

    # ボールト名
    vault_name = 'bkp-db-server-dev-test-Lambda-auto'

    # バックアップ復旧ポイントのリスト取得
    response = backup_client.list_recovery_points_by_backup_vault(
        BackupVaultName=vault_name
    )

    # 復旧ポイントが7つ以上ある場合、古い順に並び替え
    if 'RecoveryPoints' in response and len(response['RecoveryPoints']) > 7:
        sorted_recovery_points = sorted(response['RecoveryPoints'], key=lambda x: x['CreationDate'])

        # 削除する復旧ポイントの数
        num_recovery_points_to_delete = len(sorted_recovery_points) - 7

        # 古い順に復旧ポイントを削除
        for i in range(num_recovery_points_to_delete):
            recovery_point_arn = sorted_recovery_points[i]['RecoveryPointArn']
            print(f"Deleting Recovery Point: {recovery_point_arn}")
            backup_client.delete_recovery_point(BackupVaultName=vault_name, RecoveryPointArn=recovery_point_arn)

        print(f"{num_recovery_points_to_delete} old Recovery Points deleted.")

    return {
        'statusCode': 200,
        'body': 'Recovery Point management completed.'
    }
