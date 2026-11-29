# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_00:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,282 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 00:02:57 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 00:02:51 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:43 | Glencourse (Kelani Ganga) | 10.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 00:02:39 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:38 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:33 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-11-30 00:02:27 | Manampitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.071 |  |
| 2026-11-30 00:02:23 | Giriulla (Maha Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-11-30 00:02:20 | Pitabeddara (Nilwala Ganga) | 3.55 | 🟢 Normal | -0.128 |  |
| 2026-11-30 00:02:17 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 00:02:12 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 00:02:11 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | -0.025 |  |
| 2026-11-30 00:01:18 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-11-30 00:01:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:00:50 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.010 |  |
| 2026-11-30 00:00:33 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:55:59 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:50:59 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:26:31 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 23:11:06 | Panadugama (Nilwala Ganga) | 6.09 | 🟠 Minor Flood | 0.018 | 🔺 Rising |
| 2026-11-29 23:01:09 | Rathnapura (Kalu Ganga) | 3.04 | 🟢 Normal | 0.173 | 🔺 Rising |
| 2026-11-29 23:04:07 | Thawalama (Gin Ganga) | 2.09 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-11-29 23:05:38 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 23:10:04 | Magura (Kalu Ganga) | 3.01 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-11-30 00:02:57 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 23:01:23 | Thalgahagoda (Nilwala Ganga) | 1.37 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-11-30 00:02:12 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 23:03:22 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 00:02:17 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 00:02:43 | Glencourse (Kelani Ganga) | 10.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 22:01:29 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:00:33 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:55:59 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:38 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:04:08 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:26:31 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:39 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:51 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:02:23 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-29 22:05:19 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:01:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 23:02:41 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-30 00:01:18 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-11-30 00:02:23 | Giriulla (Maha Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-11-30 00:00:50 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.010 |  |
| 2026-11-29 23:02:49 | Padiyathalawa (Maduru Oya) | 0.47 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 23:04:51 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.019 |  |
| 2026-11-30 00:02:11 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | -0.025 |  |
| 2026-11-29 23:11:03 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | -0.028 |  |
| 2026-11-30 00:02:33 | Hanwella (Kelani Ganga) | 2.07 | 🟢 Normal | -0.030 |  |
| 2026-11-29 23:04:33 | Badalgama (Maha Oya) | 2.93 | 🟢 Normal | -0.062 |  |
| 2026-11-29 23:01:02 | Ellagawa (Kalu Ganga) | 6.28 | 🟢 Normal | -0.070 |  |
| 2026-11-30 00:02:27 | Manampitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.071 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-30 00:02:20 | Pitabeddara (Nilwala Ganga) | 3.55 | 🟢 Normal | -0.128 |  |
| 2026-11-29 23:04:56 | Urawa (Nilwala Ganga) | 1.98 | 🟢 Normal | -0.419 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)