# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_11:18:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,999 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **3** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 11:18:18 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.018 |  |
| 2026-12-26 11:12:48 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | 3600.000 | 🔺 Rising |
| 2026-12-26 11:12:47 | Magura (Kalu Ganga) | 1.17 | 🟢 Normal | 3600.000 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 11:05:09 | Manampitiya (Mahaweli Ganga) | 3.95 | 🟡 Alert | -0.029 |  |
| 2026-12-26 11:12:48 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | 3600.000 | 🔺 Rising |
| 2026-12-26 11:07:06 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.906 | 🔺 Rising |
| 2026-12-26 11:04:18 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.672 | 🔺 Rising |
| 2026-12-26 11:05:08 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-26 11:08:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-26 11:00:49 | Weraganthota (Mahaweli Ganga) | 0.16 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-26 11:06:30 | Panadugama (Nilwala Ganga) | 4.32 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 11:03:44 | Katharagama (Menik Ganga) | 0.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 11:02:06 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:02:44 | Giriulla (Maha Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:01:37 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-26 10:02:15 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:04:35 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:05:44 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:04:39 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:01:12 | Thanthirimale (Malwathu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:08:40 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:01:50 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 11:04:20 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-26 11:03:11 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-26 11:06:55 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-26 11:03:41 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-26 11:01:01 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-26 11:02:24 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-26 11:05:58 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-12-26 10:11:04 | Baddegama (Gin Ganga) | 2.17 | 🟢 Normal | -0.018 |  |
| 2026-12-26 11:18:18 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.018 |  |
| 2026-12-26 11:02:39 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.020 |  |
| 2026-12-26 11:08:15 | Thalgahagoda (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.030 |  |
| 2026-12-26 11:01:10 | Ellagawa (Kalu Ganga) | 5.27 | 🟢 Normal | -0.030 |  |
| 2026-12-26 11:01:38 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-12-26 11:04:27 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.037 |  |
| 2026-12-26 11:02:10 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.040 |  |
| 2026-12-26 11:01:31 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | -0.046 |  |
| 2026-12-26 11:11:39 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | -0.053 |  |
| 2026-12-26 11:07:48 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.095 |  |
| 2026-12-26 11:01:14 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | -0.203 |  |
| 2026-12-26 11:04:37 | Siyambalanduwa (Heda Oya) | 2.32 | 🟢 Normal | -0.232 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)