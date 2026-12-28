# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_08:21:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,667 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 08:21:52 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-28 08:21:11 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-28 08:10:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.43 | 🟢 Normal | -0.019 |  |
| 2026-12-28 08:09:51 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.143 |  |
| 2026-12-28 08:07:36 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | -0.010 |  |
| 2026-12-28 08:07:25 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:06:37 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.055 |  |
| 2026-12-28 08:05:35 | Peradeniya (Mahaweli Ganga) | 1.76 | 🟢 Normal | -0.019 |  |
| 2026-12-28 08:05:33 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:04:45 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | -0.127 |  |
| 2026-12-28 08:03:51 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:49 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:44 | Baddegama (Gin Ganga) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:42 | Glencourse (Kelani Ganga) | 9.44 | 🟢 Normal | -0.062 |  |
| 2026-12-28 08:03:30 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:26 | Weraganthota (Mahaweli Ganga) | -0.92 | 🟢 Normal | -0.051 |  |
| 2026-12-28 08:03:26 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:20 | Badalgama (Maha Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:13 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:10 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:02 | Hanwella (Kelani Ganga) | 1.14 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-28 08:03:00 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:42 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:40 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 08:02:39 | Ellagawa (Kalu Ganga) | 6.17 | 🟢 Normal | -0.030 |  |
| 2026-12-28 08:02:25 | Magura (Kalu Ganga) | 3.60 | 🟢 Normal | -0.152 |  |
| 2026-12-28 08:02:22 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:11 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.022 |  |
| 2026-12-28 08:02:09 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | -0.005 |  |
| 2026-12-28 08:02:07 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:03 | Putupaula (Kalu Ganga) | 1.14 | 🟢 Normal | -0.021 |  |
| 2026-12-28 08:01:46 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:01:38 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-28 08:01:29 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:01:07 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:01:06 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 08:00:59 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 08:03:02 | Hanwella (Kelani Ganga) | 1.14 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-28 05:00:09 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-28 08:02:40 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 08:01:06 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 08:21:52 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-28 08:01:29 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:42 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:01:46 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:30 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:01:07 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:05:33 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:13 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 07:01:12 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:07:25 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:44 | Baddegama (Gin Ganga) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:07 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:22 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:10 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:00 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:51 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:20 | Badalgama (Maha Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:49 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:00:59 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:03:26 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 08:02:09 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | -0.005 |  |
| 2026-12-28 08:21:11 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-28 08:01:38 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-28 08:07:36 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | -0.010 |  |
| 2026-12-28 08:05:35 | Peradeniya (Mahaweli Ganga) | 1.76 | 🟢 Normal | -0.019 |  |
| 2026-12-28 08:10:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.43 | 🟢 Normal | -0.019 |  |
| 2026-12-28 08:02:03 | Putupaula (Kalu Ganga) | 1.14 | 🟢 Normal | -0.021 |  |
| 2026-12-28 08:02:11 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.022 |  |
| 2026-12-28 08:02:39 | Ellagawa (Kalu Ganga) | 6.17 | 🟢 Normal | -0.030 |  |
| 2026-12-28 08:03:26 | Weraganthota (Mahaweli Ganga) | -0.92 | 🟢 Normal | -0.051 |  |
| 2026-12-28 08:06:37 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.055 |  |
| 2026-12-28 08:03:42 | Glencourse (Kelani Ganga) | 9.44 | 🟢 Normal | -0.062 |  |
| 2026-12-28 08:04:45 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | -0.127 |  |
| 2026-12-28 08:09:51 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.143 |  |
| 2026-12-28 08:02:25 | Magura (Kalu Ganga) | 3.60 | 🟢 Normal | -0.152 |  |

## River Water Level Charts by Station

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)