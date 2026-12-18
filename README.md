# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_11:17:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,833 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 11:17:24 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-18 11:12:19 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:10:23 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:09:51 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:08:23 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:07:15 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:07:04 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | -0.018 |  |
| 2026-12-18 11:06:22 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:06:12 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:05:56 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:05:52 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:05:46 | Magura (Kalu Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:05:43 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.028 |  |
| 2026-12-18 11:05:34 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:04:54 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 11:04:45 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.021 |  |
| 2026-12-18 11:03:54 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-18 11:03:41 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:03:27 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:03:17 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:03:10 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | -0.012 |  |
| 2026-12-18 11:03:06 | Dunamale (Aththanagalu Oya) | 1.17 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-18 11:02:59 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:02:48 | Weraganthota (Mahaweli Ganga) | -1.36 | 🟢 Normal | -0.098 |  |
| 2026-12-18 11:02:45 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:02:42 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:02:19 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | -0.031 |  |
| 2026-12-18 11:02:12 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.011 |  |
| 2026-12-18 11:02:09 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:01:45 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:39 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 11:01:20 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:19 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:11 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:10 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.095 |  |
| 2026-12-18 11:01:03 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 11:00:54 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:00:52 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.057 |  |
| 2026-12-18 11:00:31 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 11:17:24 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-18 11:03:06 | Dunamale (Aththanagalu Oya) | 1.17 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-18 11:01:03 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 11:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 11:04:54 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 11:03:17 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:06:12 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:45 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:08:23 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:10:23 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:20 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:05:56 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:04:45 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:03:27 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:12:19 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:02:59 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:02:42 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:11 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:07:15 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:05:52 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:00:54 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:39 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:00:31 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:01:19 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 11:05:34 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:03:41 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:05:46 | Magura (Kalu Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:02:09 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:06:22 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-18 11:03:54 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-18 11:02:12 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.011 |  |
| 2026-12-18 11:03:10 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | -0.012 |  |
| 2026-12-18 11:07:04 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | -0.018 |  |
| 2026-12-18 11:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.021 |  |
| 2026-12-18 11:05:43 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.028 |  |
| 2026-12-18 11:02:19 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | -0.031 |  |
| 2026-12-18 11:00:52 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.057 |  |
| 2026-12-18 11:01:10 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.095 |  |
| 2026-12-18 11:02:48 | Weraganthota (Mahaweli Ganga) | -1.36 | 🟢 Normal | -0.098 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)