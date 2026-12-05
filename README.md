# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_08:03:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,019 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **11** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 08:03:10 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-05 08:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:17 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:10 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:01:51 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 08:01:39 | Thawalama (Gin Ganga) | 2.62 | 🟢 Normal | -0.262 |  |
| 2026-12-05 08:01:36 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.061 |  |
| 2026-12-05 08:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:00:59 | Horowpothana (Yan Oya) | 3.25 | 🟢 Normal | -0.095 |  |
| 2026-12-05 07:29:23 | Horowpothana (Yan Oya) | 3.30 | 🟢 Normal | -0.095 |  |
| 2026-12-05 07:27:08 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 07:03:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.05 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-05 07:03:28 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 07:07:07 | Baddegama (Gin Ganga) | 2.81 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-05 06:08:48 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 07:02:48 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 08:01:51 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 07:09:12 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 07:02:55 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:10 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:07:40 | Galgamuwa (Mee Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:27:08 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:20:35 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:12:49 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:17 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:03:22 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:05:29 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:01:24 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:07:33 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | -0.009 |  |
| 2026-12-05 07:06:26 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | -0.009 |  |
| 2026-12-05 08:03:10 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-05 07:01:59 | Weraganthota (Mahaweli Ganga) | -0.93 | 🟢 Normal | -0.011 |  |
| 2026-12-05 07:13:16 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.012 |  |
| 2026-12-05 07:02:36 | Thanthirimale (Malwathu Oya) | 1.84 | 🟢 Normal | -0.013 |  |
| 2026-12-05 07:14:20 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.018 |  |
| 2026-12-05 07:03:12 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.021 |  |
| 2026-12-05 07:02:01 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.021 |  |
| 2026-12-05 07:03:11 | Hanwella (Kelani Ganga) | 1.94 | 🟢 Normal | -0.032 |  |
| 2026-12-05 07:08:30 | Magura (Kalu Ganga) | 3.88 | 🟢 Normal | -0.037 |  |
| 2026-12-05 07:03:12 | Ellagawa (Kalu Ganga) | 5.61 | 🟢 Normal | -0.041 |  |
| 2026-12-05 07:09:22 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | -0.044 |  |
| 2026-12-05 07:11:07 | Rathnapura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.052 |  |
| 2026-12-05 08:01:36 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.061 |  |
| 2026-12-05 07:02:28 | Panadugama (Nilwala Ganga) | 4.99 | 🟢 Normal | -0.061 |  |
| 2026-12-05 07:04:22 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | -0.068 |  |
| 2026-12-05 08:00:59 | Horowpothana (Yan Oya) | 3.25 | 🟢 Normal | -0.095 |  |
| 2026-12-05 07:13:14 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.262 |  |
| 2026-12-05 08:01:39 | Thawalama (Gin Ganga) | 2.62 | 🟢 Normal | -0.262 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)