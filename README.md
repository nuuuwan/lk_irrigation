# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_22:02:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,876 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 22:02:39 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 22:02:33 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.077 |  |
| 2026-12-31 22:02:32 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:02:30 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.095 |  |
| 2026-12-31 22:02:29 | Glencourse (Kelani Ganga) | 9.03 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-31 22:02:08 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:02:02 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.011 |  |
| 2026-12-31 22:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.021 |  |
| 2026-12-31 22:01:44 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:01:37 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:01:22 | Hanwella (Kelani Ganga) | 0.77 | 🟢 Normal | -0.053 |  |
| 2026-12-31 22:01:19 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:00:34 | Moragaswewa (Deduru Oya) | 0.94 | 🟢 Normal | -0.011 |  |
| 2026-12-31 22:00:25 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:00:16 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-31 22:00:11 | Thawalama (Gin Ganga) | 2.11 | 🟢 Normal | 0.128 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 21:13:53 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.169 | 🔺 Rising |
| 2026-12-31 21:02:02 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-31 22:00:11 | Thawalama (Gin Ganga) | 2.11 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-31 21:02:48 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-31 22:02:29 | Glencourse (Kelani Ganga) | 9.03 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-31 21:04:13 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-31 21:12:08 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 21:01:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 22:00:25 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:01:19 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:44 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:02:08 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:05:21 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:34 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:01:44 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:09:09 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:03:57 | Badalgama (Maha Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:01:37 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:07:47 | Manampitiya (Mahaweli Ganga) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 22:02:32 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:03:05 | Thanamalwila (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:07:31 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-31 22:02:39 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:02:42 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-31 22:00:16 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:06:54 | Panadugama (Nilwala Ganga) | 3.05 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:03:39 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 22:02:02 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.011 |  |
| 2026-12-31 22:00:34 | Moragaswewa (Deduru Oya) | 0.94 | 🟢 Normal | -0.011 |  |
| 2026-12-31 21:04:05 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-31 21:05:24 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-31 22:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | -0.021 |  |
| 2026-12-31 21:04:43 | Ellagawa (Kalu Ganga) | 4.92 | 🟢 Normal | -0.048 |  |
| 2026-12-31 22:01:22 | Hanwella (Kelani Ganga) | 0.77 | 🟢 Normal | -0.053 |  |
| 2026-12-31 22:02:33 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.077 |  |
| 2026-12-31 22:02:30 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.095 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)