# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_09:04:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,188 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 09:04:46 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.052 |  |
| 2026-12-04 09:04:41 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.055 |  |
| 2026-12-04 09:04:17 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:04:01 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 09:03:59 | Hanwella (Kelani Ganga) | 2.70 | 🟢 Normal | -0.070 |  |
| 2026-12-04 09:03:51 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.013 |  |
| 2026-12-04 09:03:50 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | -0.396 |  |
| 2026-12-04 09:03:47 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:03:46 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:03:38 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:03:32 | Dunamale (Aththanagalu Oya) | 2.90 | 🟢 Normal | -0.049 |  |
| 2026-12-04 09:03:03 | Magura (Kalu Ganga) | 5.38 | 🟡 Alert | -0.079 |  |
| 2026-12-04 09:03:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.27 | 🟡 Alert | 0.000 |  |
| 2026-12-04 09:02:44 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:02:36 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.049 |  |
| 2026-12-04 09:02:13 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | -0.040 |  |
| 2026-12-04 09:01:53 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:01:44 | Thalgahagoda (Nilwala Ganga) | 1.54 | 🟡 Alert | 0.012 | 🔺 Rising |
| 2026-12-04 09:01:36 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.073 |  |
| 2026-12-04 09:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-04 09:01:15 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:01:12 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-04 09:01:10 | Peradeniya (Mahaweli Ganga) | 2.27 | 🟢 Normal | -0.029 |  |
| 2026-12-04 09:00:41 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-04 09:00:24 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 09:01:44 | Thalgahagoda (Nilwala Ganga) | 1.54 | 🟡 Alert | 0.012 | 🔺 Rising |
| 2026-12-04 09:03:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.27 | 🟡 Alert | 0.000 |  |
| 2026-12-04 08:13:15 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | -0.027 |  |
| 2026-12-04 09:03:03 | Magura (Kalu Ganga) | 5.38 | 🟡 Alert | -0.079 |  |
| 2026-12-04 08:02:29 | Weraganthota (Mahaweli Ganga) | -1.65 | 🟢 Normal | 0.146 | 🔺 Rising |
| 2026-12-04 08:04:03 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 08:01:32 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-04 08:06:37 | Baddegama (Gin Ganga) | 3.05 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-04 09:04:01 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 08:03:51 | Moragaswewa (Deduru Oya) | 1.73 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 09:01:15 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:04:17 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:01:53 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:03:47 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:03:38 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:02:44 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:02:49 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:04:58 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:01:20 | Thanthirimale (Malwathu Oya) | 2.03 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:14:03 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:03:46 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 08:05:18 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-04 09:01:12 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-04 09:00:41 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-04 09:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-04 09:03:51 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.013 |  |
| 2026-12-04 09:01:10 | Peradeniya (Mahaweli Ganga) | 2.27 | 🟢 Normal | -0.029 |  |
| 2026-12-04 09:00:24 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.031 |  |
| 2026-12-04 09:02:13 | Giriulla (Maha Oya) | 1.94 | 🟢 Normal | -0.040 |  |
| 2026-12-04 08:10:00 | Badalgama (Maha Oya) | 3.24 | 🟢 Normal | -0.049 |  |
| 2026-12-04 09:02:36 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.049 |  |
| 2026-12-04 09:03:32 | Dunamale (Aththanagalu Oya) | 2.90 | 🟢 Normal | -0.049 |  |
| 2026-12-04 09:04:46 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.052 |  |
| 2026-12-04 09:04:41 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.055 |  |
| 2026-12-04 09:03:59 | Hanwella (Kelani Ganga) | 2.70 | 🟢 Normal | -0.070 |  |
| 2026-12-04 09:01:36 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.073 |  |
| 2026-12-04 08:08:13 | Glencourse (Kelani Ganga) | 10.54 | 🟢 Normal | -0.082 |  |
| 2026-12-04 07:04:25 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.151 |  |
| 2026-12-04 09:03:50 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | -0.396 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)