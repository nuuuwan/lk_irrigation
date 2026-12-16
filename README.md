# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_17:03:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,243 measurements** from **39** stations.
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
| 2026-12-16 17:03:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.55 | 🟢 Normal | -0.081 |  |
| 2026-12-16 17:02:43 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:02:39 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:02:30 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:02:13 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:02:00 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-16 17:01:57 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-16 17:01:45 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | -0.090 |  |
| 2026-12-16 17:01:01 | Moragaswewa (Deduru Oya) | 2.28 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:00:43 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-16 17:00:43 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:00:39 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:00:29 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.011 |  |
| 2026-12-16 17:00:29 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:00:13 | Manampitiya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.061 |  |
| 2026-12-16 16:14:33 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 16:04:43 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | 27.667 | 🔺 Rising |
| 2026-12-16 16:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-16 17:02:00 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-16 16:03:44 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-16 17:01:57 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-16 16:02:18 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:03:06 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:56 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:29 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:02:13 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:47 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:00:29 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:51 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:02 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:14:33 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:12:20 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.009 |  |
| 2026-12-16 16:07:13 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:02:43 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-16 15:03:27 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:02:30 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:03:49 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:40 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:00:43 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:00:29 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.011 |  |
| 2026-12-16 17:00:43 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-16 16:06:03 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.019 |  |
| 2026-12-16 16:04:27 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:04:33 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:02:39 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:01:01 | Moragaswewa (Deduru Oya) | 2.28 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:10:22 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:02:51 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.051 |  |
| 2026-12-16 16:02:21 | Baddegama (Gin Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-16 17:00:13 | Manampitiya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.061 |  |
| 2026-12-16 16:02:15 | Panadugama (Nilwala Ganga) | 4.09 | 🟢 Normal | -0.063 |  |
| 2026-12-16 16:03:17 | Hanwella (Kelani Ganga) | 2.41 | 🟢 Normal | -0.070 |  |
| 2026-12-16 17:03:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.55 | 🟢 Normal | -0.081 |  |
| 2026-12-16 17:01:45 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | -0.090 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)