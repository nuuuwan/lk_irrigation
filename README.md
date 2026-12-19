# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_20:27:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,070 measurements** from **39** stations.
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
| 2026-12-19 20:27:51 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:15:42 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:12:41 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:08:03 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-19 20:07:33 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 20:07:29 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:07:12 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:07:04 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-19 20:06:29 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 20:06:00 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | -0.009 |  |
| 2026-12-19 20:05:46 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 20:05:37 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:05:23 | Hanwella (Kelani Ganga) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-12-19 20:05:21 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:04:46 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.095 |  |
| 2026-12-19 20:04:44 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:04:11 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:03:58 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-19 20:03:50 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:12 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:11 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.08 | 🟢 Normal | -0.033 |  |
| 2026-12-19 20:03:02 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.040 |  |
| 2026-12-19 20:03:01 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | -0.023 |  |
| 2026-12-19 20:03:00 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:53 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:51 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:35 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:30 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:29 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:01:57 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:01:39 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:01:38 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:01:28 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.033 |  |
| 2026-12-19 20:01:19 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:00:43 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:00:19 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 20:07:04 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-19 20:03:58 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-19 20:05:46 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 20:08:03 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-19 20:07:33 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 20:06:29 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 20:01:39 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:00:19 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:01:19 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:12 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:53 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:51 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:27:51 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:35 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:29 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:15:42 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:50 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:00 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:30 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:12:41 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:05:37 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:05:21 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:07:29 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:00:43 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:03:11 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:06:00 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | -0.009 |  |
| 2026-12-19 20:04:11 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:01:38 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:01:57 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:07:12 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-19 20:05:23 | Hanwella (Kelani Ganga) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-12-19 20:03:01 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | -0.023 |  |
| 2026-12-19 20:01:28 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.033 |  |
| 2026-12-19 20:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.08 | 🟢 Normal | -0.033 |  |
| 2026-12-19 20:03:02 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.040 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |
| 2026-12-19 20:04:46 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.095 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)