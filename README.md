# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_13:06:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,211 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **26** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 13:06:53 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | -0.037 |  |
| 2026-12-15 13:05:20 | Badalgama (Maha Oya) | 4.03 | 🟢 Normal | -0.145 |  |
| 2026-12-15 13:05:02 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | -0.023 |  |
| 2026-12-15 13:04:46 | Manampitiya (Mahaweli Ganga) | 3.33 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-15 13:04:44 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-15 13:04:31 | Ellagawa (Kalu Ganga) | 7.04 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-15 13:03:57 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-15 13:03:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:55 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:49 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:25 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:22 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 13:03:19 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.019 |  |
| 2026-12-15 13:03:11 | Rathnapura (Kalu Ganga) | 3.50 | 🟢 Normal | -0.178 |  |
| 2026-12-15 13:03:01 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.079 |  |
| 2026-12-15 13:02:52 | Thanamalwila (Kirindi Oya) | 1.61 | 🟢 Normal | -0.050 |  |
| 2026-12-15 13:02:50 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 13:02:50 | Hanwella (Kelani Ganga) | 3.74 | 🟢 Normal | -0.131 |  |
| 2026-12-15 13:02:32 | Giriulla (Maha Oya) | 2.63 | 🟢 Normal | -0.100 |  |
| 2026-12-15 13:02:26 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-15 13:02:12 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 13:01:55 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | -0.032 |  |
| 2026-12-15 13:01:50 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 13:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:00:21 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-15 13:00:11 | Weraganthota (Mahaweli Ganga) | 0.02 | 🟢 Normal | 0.061 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 13:04:46 | Manampitiya (Mahaweli Ganga) | 3.33 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-15 13:02:50 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 12:01:48 | Panadugama (Nilwala Ganga) | 5.32 | 🟡 Alert | -0.097 |  |
| 2026-12-15 13:00:11 | Weraganthota (Mahaweli Ganga) | 0.02 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-15 13:04:31 | Ellagawa (Kalu Ganga) | 7.04 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-15 13:00:21 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-15 13:02:12 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 12:01:13 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-15 13:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:03:22 | Galgamuwa (Mee Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:25 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:55 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:04:39 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:49 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 13:03:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:11:10 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-15 13:01:50 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 13:03:57 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-15 13:03:22 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 13:03:19 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.019 |  |
| 2026-12-15 13:02:26 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-15 12:04:21 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | -0.020 |  |
| 2026-12-15 13:04:44 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-15 12:03:24 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.022 |  |
| 2026-12-15 13:05:02 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | -0.023 |  |
| 2026-12-15 13:01:55 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | -0.032 |  |
| 2026-12-15 13:06:53 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | -0.037 |  |
| 2026-12-15 12:01:24 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.040 |  |
| 2026-12-15 12:03:14 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.041 |  |
| 2026-12-15 12:05:01 | Urawa (Nilwala Ganga) | 1.36 | 🟢 Normal | -0.043 |  |
| 2026-12-15 13:02:52 | Thanamalwila (Kirindi Oya) | 1.61 | 🟢 Normal | -0.050 |  |
| 2026-12-15 13:03:01 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | -0.079 |  |
| 2026-12-15 13:02:32 | Giriulla (Maha Oya) | 2.63 | 🟢 Normal | -0.100 |  |
| 2026-12-15 13:02:50 | Hanwella (Kelani Ganga) | 3.74 | 🟢 Normal | -0.131 |  |
| 2026-12-15 13:05:20 | Badalgama (Maha Oya) | 4.03 | 🟢 Normal | -0.145 |  |
| 2026-12-15 13:03:11 | Rathnapura (Kalu Ganga) | 3.50 | 🟢 Normal | -0.178 |  |
| 2026-12-15 12:06:11 | Glencourse (Kelani Ganga) | 11.43 | 🟢 Normal | -0.203 |  |
| 2026-12-15 11:08:17 | Pitabeddara (Nilwala Ganga) | 2.17 | 🟢 Normal | -0.231 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)