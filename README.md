# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_22:07:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,556 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 22:07:17 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:06:36 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.020 |  |
| 2026-12-15 22:06:02 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-15 22:05:55 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-15 22:05:51 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | -0.021 |  |
| 2026-12-15 22:05:34 | Baddegama (Gin Ganga) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-15 22:05:33 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 22:05:10 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:05:05 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 22:04:53 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:04:49 | Panadugama (Nilwala Ganga) | 4.52 | 🟢 Normal | -0.071 |  |
| 2026-12-15 22:04:48 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:04:41 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:03:53 | Deraniyagala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 22:03:40 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:03:30 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.37 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 22:02:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:02:18 | Rathnapura (Kalu Ganga) | 2.72 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-15 22:02:15 | Glencourse (Kelani Ganga) | 11.15 | 🟢 Normal | 0.367 | 🔺 Rising |
| 2026-12-15 22:01:58 | Moragaswewa (Deduru Oya) | 3.31 | 🟢 Normal | -0.071 |  |
| 2026-12-15 22:01:54 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-15 22:01:41 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:01:36 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 22:01:11 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:01:03 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | -0.031 |  |
| 2026-12-15 22:00:41 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:00:09 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 22:05:33 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 22:01:03 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | -0.031 |  |
| 2026-12-15 22:02:15 | Glencourse (Kelani Ganga) | 11.15 | 🟢 Normal | 0.367 | 🔺 Rising |
| 2026-12-15 22:03:53 | Deraniyagala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 21:02:40 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 22:01:54 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-15 22:02:18 | Rathnapura (Kalu Ganga) | 2.72 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-15 21:02:35 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-15 22:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.37 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 22:05:05 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 22:05:55 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-15 22:01:36 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 22:04:41 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:00:09 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:02:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:04:53 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:04:48 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:01:11 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:03:40 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:45 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:48 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:01:41 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:05:10 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:03:30 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:07:17 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:02:30 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:00:41 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 22:06:36 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.020 |  |
| 2026-12-15 22:05:34 | Baddegama (Gin Ganga) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-15 22:05:51 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | -0.021 |  |
| 2026-12-15 22:06:02 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-15 21:02:07 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-15 20:04:05 | Ellagawa (Kalu Ganga) | 7.65 | 🟢 Normal | -0.053 |  |
| 2026-12-15 22:01:58 | Moragaswewa (Deduru Oya) | 3.31 | 🟢 Normal | -0.071 |  |
| 2026-12-15 22:04:49 | Panadugama (Nilwala Ganga) | 4.52 | 🟢 Normal | -0.071 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)