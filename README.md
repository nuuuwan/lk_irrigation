# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_13:11:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,574 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 13:11:15 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.019 |  |
| 2026-12-02 13:09:46 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-02 13:08:52 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-02 13:07:44 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.042 |  |
| 2026-12-02 13:06:45 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:06:37 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-02 13:06:02 | Peradeniya (Mahaweli Ganga) | 2.81 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 13:05:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.077 |  |
| 2026-12-02 13:05:37 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-02 13:05:26 | Badalgama (Maha Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:05:22 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | -0.040 |  |
| 2026-12-02 13:05:21 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:05:19 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 13:04:52 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-02 13:04:35 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:04:31 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-12-02 13:04:09 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:03:48 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.053 |  |
| 2026-12-02 13:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-02 13:03:06 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:03:06 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:03:05 | Moragaswewa (Deduru Oya) | 0.46 | 🟢 Normal | -0.020 |  |
| 2026-12-02 13:03:04 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.040 |  |
| 2026-12-02 13:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:03:01 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.011 |  |
| 2026-12-02 13:02:54 | Glencourse (Kelani Ganga) | 9.68 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 13:02:52 | Manampitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 13:02:49 | Thanthirimale (Malwathu Oya) | 1.52 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 13:02:48 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:02:37 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.042 |  |
| 2026-12-02 13:02:22 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:02:16 | Nakkala (Kumbukkan Oya) | 0.94 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 13:02:11 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:02:07 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:02:06 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:01:52 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:01:29 | Weraganthota (Mahaweli Ganga) | -1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:00:14 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:00:10 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 13:05:37 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-02 13:02:16 | Nakkala (Kumbukkan Oya) | 0.94 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 13:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-02 13:02:49 | Thanthirimale (Malwathu Oya) | 1.52 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 13:06:37 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-02 13:02:54 | Glencourse (Kelani Ganga) | 9.68 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 13:06:02 | Peradeniya (Mahaweli Ganga) | 2.81 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 13:08:52 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-02 13:02:52 | Manampitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 13:09:46 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-02 13:00:14 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:02:22 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:01:29 | Weraganthota (Mahaweli Ganga) | -1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:02:07 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:03:06 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 13:05:19 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 13:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:04:35 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:02:48 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:02:06 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:05:21 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:01:52 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:00:10 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:03:06 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:05:26 | Badalgama (Maha Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:06:45 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:02:11 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:04:09 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 13:03:01 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.011 |  |
| 2026-12-02 13:11:15 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.019 |  |
| 2026-12-02 13:04:31 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-12-02 13:03:05 | Moragaswewa (Deduru Oya) | 0.46 | 🟢 Normal | -0.020 |  |
| 2026-12-02 13:04:52 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-02 13:05:22 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | -0.040 |  |
| 2026-12-02 13:03:04 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.040 |  |
| 2026-12-02 13:02:37 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.042 |  |
| 2026-12-02 13:07:44 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | -0.042 |  |
| 2026-12-02 13:03:48 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.053 |  |
| 2026-12-02 13:05:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.077 |  |

## River Water Level Charts by Station

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)