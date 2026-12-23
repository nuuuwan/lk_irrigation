# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_22:28:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,732 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 22:28:09 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:15:45 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:14:44 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 22:09:03 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:09:00 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-23 22:08:53 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-23 22:08:19 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | 0.727 | 🔺 Rising |
| 2026-12-23 22:06:34 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 22:06:09 | Baddegama (Gin Ganga) | 1.67 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-23 22:05:45 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | -0.040 |  |
| 2026-12-23 22:05:06 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:03:52 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-23 22:03:44 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:03:09 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 22:03:01 | Manampitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-23 22:02:59 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 22:02:38 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-23 22:02:36 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.021 |  |
| 2026-12-23 22:02:30 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | -0.030 |  |
| 2026-12-23 22:02:29 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-23 22:02:16 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:02:14 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:02:08 | Moragaswewa (Deduru Oya) | 0.65 | 🟢 Normal | -0.025 |  |
| 2026-12-23 22:02:04 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:02:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.029 |  |
| 2026-12-23 22:01:50 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-23 22:01:50 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:49 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:35 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:26 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:23 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:22 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-23 22:01:16 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:13 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-23 22:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:00:15 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 22:08:19 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | 0.727 | 🔺 Rising |
| 2026-12-23 22:01:22 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-23 22:08:53 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-23 22:01:13 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-23 22:02:29 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-23 22:06:09 | Baddegama (Gin Ganga) | 1.67 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-23 22:02:38 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-23 22:03:09 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 22:02:59 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 22:06:34 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 22:09:00 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-23 22:00:15 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 22:14:44 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:02:04 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:03:44 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:26 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:49 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:35 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:02:16 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:02:14 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:15:45 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:05:06 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:16 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:28:09 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:09:03 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:23 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:50 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 22:01:50 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-23 22:03:01 | Manampitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-23 22:03:52 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-23 22:02:36 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.021 |  |
| 2026-12-23 22:02:08 | Moragaswewa (Deduru Oya) | 0.65 | 🟢 Normal | -0.025 |  |
| 2026-12-23 22:02:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.029 |  |
| 2026-12-23 22:02:30 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | -0.030 |  |
| 2026-12-23 22:05:45 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | -0.040 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)