# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_11:03:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,014 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 11:03:06 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:03:04 | Rathnapura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.061 |  |
| 2026-12-16 11:03:02 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.080 |  |
| 2026-12-16 11:02:46 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:23 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:09 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-16 11:02:02 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.081 |  |
| 2026-12-16 11:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:01:53 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:01:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:28 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:27 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | -0.029 |  |
| 2026-12-16 11:01:20 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:16 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-16 11:00:37 | Weraganthota (Mahaweli Ganga) | -1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:00:30 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:00:10 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:59:39 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 11:01:28 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:00:10 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:46 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:05 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:59:39 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:23 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:04:30 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:13:20 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:00:30 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:20 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:03:02 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:00:37 | Weraganthota (Mahaweli Ganga) | -1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:02:11 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:01:31 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:02:09 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:04:17 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.011 |  |
| 2026-12-16 10:01:44 | Thanthirimale (Malwathu Oya) | 2.30 | 🟢 Normal | -0.020 |  |
| 2026-12-16 11:01:16 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-16 10:04:23 | Peradeniya (Mahaweli Ganga) | 3.28 | 🟢 Normal | -0.021 |  |
| 2026-12-16 11:01:53 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:03:06 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | -0.022 |  |
| 2026-12-16 10:06:59 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.025 |  |
| 2026-12-16 11:01:27 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | -0.029 |  |
| 2026-12-16 10:07:45 | Badalgama (Maha Oya) | 3.13 | 🟢 Normal | -0.038 |  |
| 2026-12-16 10:02:24 | Panadugama (Nilwala Ganga) | 4.37 | 🟢 Normal | -0.041 |  |
| 2026-12-16 10:04:40 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | -0.048 |  |
| 2026-12-16 10:00:49 | Moragaswewa (Deduru Oya) | 2.51 | 🟢 Normal | -0.054 |  |
| 2026-12-16 10:05:30 | Giriulla (Maha Oya) | 1.92 | 🟢 Normal | -0.059 |  |
| 2026-12-16 10:05:12 | Putupaula (Kalu Ganga) | 1.37 | 🟢 Normal | -0.059 |  |
| 2026-12-16 10:02:54 | Ellagawa (Kalu Ganga) | 6.52 | 🟢 Normal | -0.061 |  |
| 2026-12-16 11:03:04 | Rathnapura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:02:59 | Glencourse (Kelani Ganga) | 10.58 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:03:59 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.074 |  |
| 2026-12-16 11:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.080 |  |
| 2026-12-16 11:02:02 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.081 |  |
| 2026-12-16 10:04:27 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)