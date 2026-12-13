# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_04:02:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,955 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **13** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 04:02:47 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-14 04:02:38 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-14 04:02:23 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:02:03 | Glencourse (Kelani Ganga) | 10.55 | 🟢 Normal | -0.117 |  |
| 2026-12-14 04:02:02 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:01:37 | Wellawaya (Kirindi Oya) | 0.86 | 🟢 Normal | -0.110 |  |
| 2026-12-14 04:01:31 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-14 04:01:24 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:01:23 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:00:54 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.021 |  |
| 2026-12-14 04:00:52 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:00:49 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.576 | 🔺 Rising |
| 2026-12-14 04:00:48 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 03:03:47 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | -0.208 |  |
| 2026-12-14 04:00:49 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.576 | 🔺 Rising |
| 2026-12-14 03:04:10 | Giriulla (Maha Oya) | 2.05 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-14 04:02:47 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-14 04:02:38 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 03:07:38 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-14 03:03:50 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-14 03:05:51 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-14 03:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.91 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-14 03:08:28 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-14 04:00:48 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 03:01:17 | Padiyathalawa (Maduru Oya) | 1.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 03:06:20 | Badalgama (Maha Oya) | 3.11 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 03:11:37 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-14 04:02:02 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:01:24 | Moragaswewa (Deduru Oya) | 4.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 04:02:23 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 03:05:09 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 03:01:53 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:01:23 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:00:52 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-14 04:01:31 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-14 03:02:37 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-14 03:01:48 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-14 03:04:57 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.011 |  |
| 2026-12-14 03:13:48 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.017 |  |
| 2026-12-14 03:02:26 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.019 |  |
| 2026-12-14 04:00:54 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.021 |  |
| 2026-12-14 03:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.023 |  |
| 2026-12-14 03:04:22 | Peradeniya (Mahaweli Ganga) | 3.70 | 🟢 Normal | -0.040 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-14 03:04:44 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.041 |  |
| 2026-12-14 03:15:28 | Magura (Kalu Ganga) | 3.00 | 🟢 Normal | -0.067 |  |
| 2026-12-14 03:00:10 | Siyambalanduwa (Heda Oya) | 1.33 | 🟢 Normal | -0.077 |  |
| 2026-12-14 03:08:05 | Rathnapura (Kalu Ganga) | 2.34 | 🟢 Normal | -0.086 |  |
| 2026-12-14 04:01:37 | Wellawaya (Kirindi Oya) | 0.86 | 🟢 Normal | -0.110 |  |
| 2026-12-14 04:02:03 | Glencourse (Kelani Ganga) | 10.55 | 🟢 Normal | -0.117 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)