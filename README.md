# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_18:27:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,420 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 18:27:58 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:10:19 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.022 |  |
| 2026-12-15 18:10:12 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-15 18:06:42 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:06:34 | Ellagawa (Kalu Ganga) | 7.42 | 🟢 Normal | 0.335 | 🔺 Rising |
| 2026-12-15 18:06:33 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 18:06:27 | Panadugama (Nilwala Ganga) | 4.80 | 🟢 Normal | -0.092 |  |
| 2026-12-15 18:06:17 | Hanwella (Kelani Ganga) | 3.11 | 🟢 Normal | -0.118 |  |
| 2026-12-15 18:05:38 | Deraniyagala (Kelani Ganga) | 1.26 | 🟢 Normal | 0.214 | 🔺 Rising |
| 2026-12-15 18:05:36 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:05:26 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.039 |  |
| 2026-12-15 18:05:22 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-15 18:05:12 | Urawa (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.022 |  |
| 2026-12-15 18:04:49 | Rathnapura (Kalu Ganga) | 2.76 | 🟢 Normal | -0.074 |  |
| 2026-12-15 18:04:47 | Moragaswewa (Deduru Oya) | 3.57 | 🟢 Normal | -0.104 |  |
| 2026-12-15 18:04:42 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-15 18:04:41 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.031 |  |
| 2026-12-15 18:04:18 | Glencourse (Kelani Ganga) | 10.66 | 🟢 Normal | -0.119 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:03:51 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-12-15 18:03:50 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:03:48 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:02:57 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | -0.050 |  |
| 2026-12-15 18:02:43 | Dunamale (Aththanagalu Oya) | 2.06 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 18:02:41 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 18:02:35 | Baddegama (Gin Ganga) | 2.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:02:20 | Badalgama (Maha Oya) | 3.52 | 🟢 Normal | -0.073 |  |
| 2026-12-15 18:02:18 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-15 18:02:06 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 18:02:05 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | -0.090 |  |
| 2026-12-15 18:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 18:01:52 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | -0.020 |  |
| 2026-12-15 18:01:37 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:31 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:00:41 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 18:00:24 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.030 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 18:03:51 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-12-15 18:02:57 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | -0.050 |  |
| 2026-12-15 18:06:34 | Ellagawa (Kalu Ganga) | 7.42 | 🟢 Normal | 0.335 | 🔺 Rising |
| 2026-12-15 18:05:38 | Deraniyagala (Kelani Ganga) | 1.26 | 🟢 Normal | 0.214 | 🔺 Rising |
| 2026-12-15 18:10:12 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-15 18:04:42 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-15 18:02:43 | Dunamale (Aththanagalu Oya) | 2.06 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 18:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-15 18:06:33 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 18:02:41 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 18:05:22 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-15 18:00:41 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 18:02:06 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 18:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 17:07:25 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:37 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:05:36 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:31 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:06:42 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:27:58 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:03:50 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:02:35 | Baddegama (Gin Ganga) | 2.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:02:18 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:01:52 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | -0.020 |  |
| 2026-12-15 18:10:19 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.022 |  |
| 2026-12-15 18:05:12 | Urawa (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.022 |  |
| 2026-12-15 18:00:24 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.030 |  |
| 2026-12-15 18:04:41 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.031 |  |
| 2026-12-15 18:05:26 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.039 |  |
| 2026-12-15 18:02:20 | Badalgama (Maha Oya) | 3.52 | 🟢 Normal | -0.073 |  |
| 2026-12-15 18:04:49 | Rathnapura (Kalu Ganga) | 2.76 | 🟢 Normal | -0.074 |  |
| 2026-12-15 18:02:05 | Giriulla (Maha Oya) | 2.26 | 🟢 Normal | -0.090 |  |
| 2026-12-15 18:06:27 | Panadugama (Nilwala Ganga) | 4.80 | 🟢 Normal | -0.092 |  |
| 2026-12-15 18:04:47 | Moragaswewa (Deduru Oya) | 3.57 | 🟢 Normal | -0.104 |  |
| 2026-12-15 18:06:17 | Hanwella (Kelani Ganga) | 3.11 | 🟢 Normal | -0.118 |  |
| 2026-12-15 18:04:18 | Glencourse (Kelani Ganga) | 10.66 | 🟢 Normal | -0.119 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)