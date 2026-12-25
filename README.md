# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_10:03:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,038 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 10:03:30 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-25 10:03:26 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:02:55 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:02:40 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | -0.011 |  |
| 2026-12-25 10:01:58 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.113 |  |
| 2026-12-25 10:01:52 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.364 | 🔺 Rising |
| 2026-12-25 10:01:50 | Siyambalanduwa (Heda Oya) | 2.49 | 🟢 Normal | -0.558 |  |
| 2026-12-25 10:01:48 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:42 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:22 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:11 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:01:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:00:26 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.141 |  |
| 2026-12-25 10:00:25 | Weraganthota (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 10:01:52 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.364 | 🔺 Rising |
| 2026-12-25 10:03:30 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-25 09:01:37 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-25 09:15:08 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-25 09:01:23 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 09:00:21 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:00:25 | Weraganthota (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:01:22 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:07:28 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 10:01:42 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:09:22 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:07:46 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:09:00 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:03:26 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:55 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:48 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:25 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:07:08 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:26 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:10:11 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:01:30 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:00:21 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 10:01:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:05:43 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:01:11 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-25 10:02:40 | Rathnapura (Kalu Ganga) | 1.17 | 🟢 Normal | -0.011 |  |
| 2026-12-25 09:14:04 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.013 |  |
| 2026-12-25 09:08:38 | Baddegama (Gin Ganga) | 2.12 | 🟢 Normal | -0.019 |  |
| 2026-12-25 08:08:18 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.023 |  |
| 2026-12-25 09:03:07 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.023 |  |
| 2026-12-25 09:04:51 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.031 |  |
| 2026-12-25 08:22:34 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.095 |  |
| 2026-12-25 09:04:59 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.110 |  |
| 2026-12-25 10:01:58 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.113 |  |
| 2026-12-25 10:00:26 | Nakkala (Kumbukkan Oya) | 1.96 | 🟢 Normal | -0.141 |  |
| 2026-12-25 09:05:54 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.143 |  |
| 2026-12-25 09:01:51 | Thaldena (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.170 |  |
| 2026-12-25 10:01:50 | Siyambalanduwa (Heda Oya) | 2.49 | 🟢 Normal | -0.558 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)