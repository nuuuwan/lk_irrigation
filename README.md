# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_09:12:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,708 measurements** from **39** stations.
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
| 2026-12-28 09:12:10 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:11:59 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.140 |  |
| 2026-12-28 09:10:33 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.005 |  |
| 2026-12-28 09:07:48 | Peradeniya (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.019 |  |
| 2026-12-28 09:06:37 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-28 09:06:06 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:05:43 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:05:41 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.124 |  |
| 2026-12-28 09:05:38 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:05:25 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:04:58 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 09:04:46 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | -0.019 |  |
| 2026-12-28 09:04:12 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:04:00 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:04:00 | Rathnapura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.078 |  |
| 2026-12-28 09:03:57 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:55 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:54 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.44 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-28 09:03:46 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:13 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:10 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-28 09:03:00 | Putupaula (Kalu Ganga) | 1.10 | 🟢 Normal | -0.039 |  |
| 2026-12-28 09:02:59 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 09:02:56 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:43 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:40 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:40 | Glencourse (Kelani Ganga) | 9.36 | 🟢 Normal | -0.081 |  |
| 2026-12-28 09:02:38 | Badalgama (Maha Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:38 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | -0.052 |  |
| 2026-12-28 09:02:31 | Magura (Kalu Ganga) | 3.37 | 🟢 Normal | -0.230 |  |
| 2026-12-28 09:02:29 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:29 | Baddegama (Gin Ganga) | 1.91 | 🟢 Normal | -0.031 |  |
| 2026-12-28 09:01:54 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:40 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:39 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-28 09:01:30 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:06 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:00:46 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-28 09:00:39 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:00:37 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 09:03:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.44 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-28 09:02:59 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 09:04:58 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 09:10:33 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.005 |  |
| 2026-12-28 09:02:56 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:05:43 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:06 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:30 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:40 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:04:00 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:57 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:29 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:05:25 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:00:37 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:43 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:12:10 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:06:06 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:46 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:38 | Badalgama (Maha Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:04:12 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:40 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:00:39 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:05:38 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:03:13 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:54 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:01:39 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-28 09:00:46 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-28 09:06:37 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-28 09:07:48 | Peradeniya (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.019 |  |
| 2026-12-28 09:04:46 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | -0.019 |  |
| 2026-12-28 09:03:10 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-28 09:02:29 | Baddegama (Gin Ganga) | 1.91 | 🟢 Normal | -0.031 |  |
| 2026-12-28 09:03:00 | Putupaula (Kalu Ganga) | 1.10 | 🟢 Normal | -0.039 |  |
| 2026-12-28 09:02:38 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | -0.052 |  |
| 2026-12-28 09:04:00 | Rathnapura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.078 |  |
| 2026-12-28 09:02:40 | Glencourse (Kelani Ganga) | 9.36 | 🟢 Normal | -0.081 |  |
| 2026-12-28 09:05:41 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.124 |  |
| 2026-12-28 09:11:59 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.140 |  |
| 2026-12-28 09:02:31 | Magura (Kalu Ganga) | 3.37 | 🟢 Normal | -0.230 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)