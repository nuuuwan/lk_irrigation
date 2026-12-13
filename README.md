# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_17:03:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,563 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 17:03:26 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:03:18 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-13 17:03:16 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:03:07 | Thanthirimale (Malwathu Oya) | 2.64 | 🟢 Normal | -0.040 |  |
| 2026-12-13 17:02:51 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:36 | Hanwella (Kelani Ganga) | 1.95 | 🟢 Normal | -0.051 |  |
| 2026-12-13 17:02:20 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.080 |  |
| 2026-12-13 17:02:14 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:12 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:12 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 17:02:08 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:02:03 | Moragaswewa (Deduru Oya) | 3.84 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-13 17:01:47 | Wellawaya (Kirindi Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:01:26 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-13 17:01:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.021 |  |
| 2026-12-13 17:01:14 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-13 17:01:08 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.060 |  |
| 2026-12-13 17:00:39 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:31:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 16:00:40 | Manampitiya (Mahaweli Ganga) | 4.63 | 🟠 Minor Flood | -0.120 |  |
| 2026-12-13 16:01:19 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-13 17:03:18 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-13 16:06:05 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-13 16:07:28 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-13 17:02:03 | Moragaswewa (Deduru Oya) | 3.84 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-13 17:01:26 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-13 16:01:01 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 17:02:12 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 16:07:16 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 16:07:55 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 16:18:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-13 16:13:02 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-13 16:01:54 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-13 17:01:47 | Wellawaya (Kirindi Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:31:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:00:39 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:12 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:04:02 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:14 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:02:51 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:03:06 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:03:33 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:09:36 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:07:41 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-13 17:03:26 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 16:15:44 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.008 |  |
| 2026-12-13 17:01:14 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-13 16:06:25 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-13 16:17:49 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.017 |  |
| 2026-12-13 17:02:08 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:03:16 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-13 17:01:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.021 |  |
| 2026-12-13 16:04:39 | Panadugama (Nilwala Ganga) | 3.43 | 🟢 Normal | -0.029 |  |
| 2026-12-13 17:03:07 | Thanthirimale (Malwathu Oya) | 2.64 | 🟢 Normal | -0.040 |  |
| 2026-12-13 16:02:58 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.050 |  |
| 2026-12-13 17:02:36 | Hanwella (Kelani Ganga) | 1.95 | 🟢 Normal | -0.051 |  |
| 2026-12-13 17:01:08 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | -0.060 |  |
| 2026-12-13 17:02:20 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.080 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)