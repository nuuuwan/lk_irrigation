# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_13:02:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,952 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 13:02:59 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-27 13:02:52 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:50 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:02:40 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:33 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | -0.252 |  |
| 2026-12-27 13:02:25 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.049 |  |
| 2026-12-27 13:01:58 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.035 |  |
| 2026-12-27 13:01:55 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:48 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:40 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.020 |  |
| 2026-12-27 13:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:31 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:28 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:20 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.121 |  |
| 2026-12-27 13:01:20 | Padiyathalawa (Maduru Oya) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:00:54 | Thanthirimale (Malwathu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:00:38 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.047 |  |
| 2026-12-27 13:00:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 12:03:15 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 13:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:03:01 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:02:50 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:09:21 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:01:13 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:55 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:04:40 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:05:22 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:03:47 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:00:54 | Thanthirimale (Malwathu Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:02:54 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:02:44 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:31 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 12:22:58 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.001 |  |
| 2026-12-27 12:08:50 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-27 12:05:23 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:52 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:00:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 12:03:18 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:02:40 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-27 12:03:42 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-27 12:00:18 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:01:28 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:20 | Padiyathalawa (Maduru Oya) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-27 13:01:48 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.011 |  |
| 2026-12-27 12:16:52 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | -0.016 |  |
| 2026-12-27 13:01:40 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.020 |  |
| 2026-12-27 13:02:59 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.021 |  |
| 2026-12-27 12:20:49 | Panadugama (Nilwala Ganga) | 3.51 | 🟢 Normal | -0.034 |  |
| 2026-12-27 13:01:58 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.035 |  |
| 2026-12-27 12:11:12 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.040 |  |
| 2026-12-27 13:00:38 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.047 |  |
| 2026-12-27 13:02:25 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.049 |  |
| 2026-12-27 12:14:28 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.056 |  |
| 2026-12-27 12:01:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.06 | 🟢 Normal | -0.094 |  |
| 2026-12-27 13:01:20 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.121 |  |
| 2026-12-27 13:02:33 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | -0.252 |  |
| 2026-12-27 12:02:55 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -21.000 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)