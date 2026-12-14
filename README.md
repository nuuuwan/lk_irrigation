# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_14:26:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,364 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 14:26:19 | Badalgama (Maha Oya) | 3.32 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:19:37 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.107 |  |
| 2026-12-14 14:16:23 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 14:15:24 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.030 |  |
| 2026-12-14 14:15:23 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:15:20 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:13:14 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | -0.018 |  |
| 2026-12-14 14:12:48 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 14:12:32 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:10:51 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-12-14 14:09:17 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.049 |  |
| 2026-12-14 14:07:31 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | -0.054 |  |
| 2026-12-14 14:06:11 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.020 |  |
| 2026-12-14 14:06:04 | Thanthirimale (Malwathu Oya) | 2.53 | 🟢 Normal | -0.010 |  |
| 2026-12-14 14:05:54 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:05:50 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.009 |  |
| 2026-12-14 14:05:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:05:01 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 14:04:25 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:03:41 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:03:38 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.022 |  |
| 2026-12-14 14:03:31 | Moragaswewa (Deduru Oya) | 4.08 | 🟢 Normal | -0.021 |  |
| 2026-12-14 14:03:18 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:03:13 | Badalgama (Maha Oya) | 3.32 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:02:34 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-14 14:02:31 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 14:02:28 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.050 |  |
| 2026-12-14 14:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.01 | 🟢 Normal | -0.104 |  |
| 2026-12-14 14:02:16 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | -0.052 |  |
| 2026-12-14 14:02:12 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:01:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:01:36 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-14 14:01:28 | Weraganthota (Mahaweli Ganga) | 0.28 | 🟢 Normal | 0.400 | 🔺 Rising |
| 2026-12-14 14:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-14 14:01:12 | Giriulla (Maha Oya) | 2.09 | 🟢 Normal | -0.043 |  |
| 2026-12-14 14:01:08 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:00:54 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:00:10 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:58:51 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 14:07:31 | Manampitiya (Mahaweli Ganga) | 3.50 | 🟡 Alert | -0.054 |  |
| 2026-12-14 14:01:28 | Weraganthota (Mahaweli Ganga) | 0.28 | 🟢 Normal | 0.400 | 🔺 Rising |
| 2026-12-14 14:16:23 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 14:05:01 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 14:02:31 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 14:12:48 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 14:04:25 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:00:10 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:01:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:12:32 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:05:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:02:12 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:00:54 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:01:08 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:58:51 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:15:23 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:03:41 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:03:18 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:26:19 | Badalgama (Maha Oya) | 3.32 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:15:20 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:05:54 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.000 |  |
| 2026-12-14 14:10:51 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-12-14 14:05:50 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.009 |  |
| 2026-12-14 14:06:04 | Thanthirimale (Malwathu Oya) | 2.53 | 🟢 Normal | -0.010 |  |
| 2026-12-14 14:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-14 14:02:34 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-14 14:13:14 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | -0.018 |  |
| 2026-12-14 13:05:45 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-14 14:06:11 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.020 |  |
| 2026-12-14 14:01:36 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-14 14:03:31 | Moragaswewa (Deduru Oya) | 4.08 | 🟢 Normal | -0.021 |  |
| 2026-12-14 14:03:38 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | -0.022 |  |
| 2026-12-14 14:15:24 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.030 |  |
| 2026-12-14 14:01:12 | Giriulla (Maha Oya) | 2.09 | 🟢 Normal | -0.043 |  |
| 2026-12-14 14:09:17 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.049 |  |
| 2026-12-14 14:02:28 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.050 |  |
| 2026-12-14 14:02:16 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | -0.052 |  |
| 2026-12-14 14:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.01 | 🟢 Normal | -0.104 |  |
| 2026-12-14 14:19:37 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.107 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)