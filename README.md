# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_13:02:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,154 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 13:02:58 | Weraganthota (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.339 | 🔺 Rising |
| 2026-12-25 13:02:50 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:50 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:44 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:02:44 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:39 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:02:35 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-25 13:02:26 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:17 | Moragaswewa (Deduru Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 13:02:11 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.077 |  |
| 2026-12-25 13:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:01:32 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:00:33 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.212 |  |
| 2026-12-25 12:35:45 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 12:03:54 | Manampitiya (Mahaweli Ganga) | 3.54 | 🟡 Alert | 0.244 | 🔺 Rising |
| 2026-12-25 12:03:33 | Padiyathalawa (Maduru Oya) | 3.40 | 🟢 Normal | 0.999 | 🔺 Rising |
| 2026-12-25 13:02:58 | Weraganthota (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.339 | 🔺 Rising |
| 2026-12-25 13:02:35 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-25 12:06:14 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 13:02:17 | Moragaswewa (Deduru Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 13:02:50 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:26 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:35:45 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:01:54 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:04:29 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:06:07 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:44 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:01:32 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:50 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:04:03 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:07:52 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:03:16 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:08:04 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:00:37 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:05:46 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:07:38 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:00:30 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:39 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:02:44 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-25 12:01:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.76 | 🟢 Normal | -0.020 |  |
| 2026-12-25 12:06:31 | Rathnapura (Kalu Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-25 12:08:05 | Panadugama (Nilwala Ganga) | 3.97 | 🟢 Normal | -0.022 |  |
| 2026-12-25 12:08:09 | Baddegama (Gin Ganga) | 2.06 | 🟢 Normal | -0.037 |  |
| 2026-12-25 12:02:10 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.040 |  |
| 2026-12-25 12:07:35 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.041 |  |
| 2026-12-25 12:08:22 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.048 |  |
| 2026-12-25 13:02:11 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.077 |  |
| 2026-12-25 12:03:45 | Thaldena (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.079 |  |
| 2026-12-25 12:00:45 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | -0.109 |  |
| 2026-12-25 12:04:05 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.132 |  |
| 2026-12-25 13:00:33 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.212 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)