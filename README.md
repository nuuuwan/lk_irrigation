# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_11:03:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,194 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **23** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 11:03:25 | Panadugama (Nilwala Ganga) | 3.89 | 🟢 Normal | -0.061 |  |
| 2026-12-24 11:03:17 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-12-24 11:03:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 11:03:04 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:03:03 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:42 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.022 |  |
| 2026-12-24 11:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:02:22 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:02:11 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:10 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:02:10 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-24 11:02:09 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-24 11:01:49 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:01:27 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:01:22 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-24 11:01:03 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:01:01 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-24 11:00:52 | Moraketiya (Walawe Ganga) | 1.36 | 🟢 Normal | 0.365 | 🔺 Rising |
| 2026-12-24 11:00:11 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:32:35 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.008 |  |
| 2026-12-24 10:29:02 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.029 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 11:00:52 | Moraketiya (Walawe Ganga) | 1.36 | 🟢 Normal | 0.365 | 🔺 Rising |
| 2026-12-24 10:04:43 | Padiyathalawa (Maduru Oya) | 2.15 | 🟢 Normal | 0.331 | 🔺 Rising |
| 2026-12-24 11:02:09 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | 0.222 | 🔺 Rising |
| 2026-12-24 10:04:02 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-24 10:04:46 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-24 11:02:10 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-24 11:01:01 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-24 11:03:14 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 11:02:10 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 10:03:20 | Manampitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:03:04 | Ellagawa (Kalu Ganga) | 4.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 11:00:11 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:46 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:02:35 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:02:22 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:01:52 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:11:18 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:03:14 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:07:04 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:01:03 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 11:01:27 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 10:32:35 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.008 |  |
| 2026-12-24 11:03:03 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:01:49 | Siyambalanduwa (Heda Oya) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:02:11 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-24 10:03:08 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-24 11:03:17 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-12-24 10:04:10 | Baddegama (Gin Ganga) | 1.72 | 🟢 Normal | -0.019 |  |
| 2026-12-24 11:01:22 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-24 10:02:20 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.021 |  |
| 2026-12-24 11:02:42 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.022 |  |
| 2026-12-24 10:29:02 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.029 |  |
| 2026-12-24 10:11:08 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | -0.035 |  |
| 2026-12-24 10:04:13 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.039 |  |
| 2026-12-24 11:03:25 | Panadugama (Nilwala Ganga) | 3.89 | 🟢 Normal | -0.061 |  |
| 2026-12-24 10:08:41 | Magura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.084 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)