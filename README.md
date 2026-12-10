# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_03:03:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,211 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 03:03:15 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | -0.005 |  |
| 2026-12-11 03:02:22 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:21 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:02:13 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:01:58 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 03:01:02 | Nakkala (Kumbukkan Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:00:58 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 03:00:56 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-11 02:58:51 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.016 |  |
| 2026-12-11 02:47:01 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | -0.073 |  |
| 2026-12-11 02:37:33 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.012 |  |
| 2026-12-11 02:32:37 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:32:20 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-11 02:31:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 5.023 | 🔺 Rising |
| 2026-12-11 02:31:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 5.023 | 🔺 Rising |
| 2026-12-11 02:25:29 | Thalgahagoda (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.018 |  |
| 2026-12-11 02:16:41 | Manampitiya (Mahaweli Ganga) | 4.18 | 🟡 Alert | -0.090 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-11 02:16:41 | Manampitiya (Mahaweli Ganga) | 4.18 | 🟡 Alert | -0.090 |  |
| 2026-12-11 02:31:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 5.023 | 🔺 Rising |
| 2026-12-11 02:03:14 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-11 02:32:20 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-11 03:00:56 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-11 03:00:58 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-11 03:01:58 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 03:02:13 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:32:37 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:02:13 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:02:57 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:05:54 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:02:52 | Katharagama (Menik Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:06:07 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:02:22 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:00:40 | Peradeniya (Mahaweli Ganga) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:03:40 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 02:08:10 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 03:03:15 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | -0.005 |  |
| 2026-12-11 02:03:10 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-11 02:03:28 | Thaldena (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 02:37:33 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.012 |  |
| 2026-12-11 02:58:51 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.016 |  |
| 2026-12-11 02:25:29 | Thalgahagoda (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.018 |  |
| 2026-12-11 00:02:28 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.018 |  |
| 2026-12-11 03:01:02 | Nakkala (Kumbukkan Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-11 03:02:21 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.020 |  |
| 2026-12-11 02:08:32 | Dunamale (Aththanagalu Oya) | 1.58 | 🟢 Normal | -0.028 |  |
| 2026-12-11 02:02:15 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.030 |  |
| 2026-12-11 02:03:34 | Giriulla (Maha Oya) | 2.28 | 🟢 Normal | -0.030 |  |
| 2026-12-11 02:05:57 | Hanwella (Kelani Ganga) | 1.84 | 🟢 Normal | -0.031 |  |
| 2026-12-11 02:02:08 | Badalgama (Maha Oya) | 3.45 | 🟢 Normal | -0.031 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-11 02:47:01 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | -0.073 |  |
| 2026-12-11 02:02:29 | Moragaswewa (Deduru Oya) | 4.18 | 🟢 Normal | -0.090 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-11 02:03:28 | Panadugama (Nilwala Ganga) | 3.77 | 🟢 Normal | -1.800 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)