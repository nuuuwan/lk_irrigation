# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_12:13:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,824 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 12:13:31 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | -0.053 |  |
| 2026-12-28 12:12:34 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:11:11 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:11:08 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.027 |  |
| 2026-12-28 12:07:31 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:07:22 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:07:03 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-28 12:06:43 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:06:38 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:05:53 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:05:47 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -1.992 |  |
| 2026-12-28 12:05:12 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.059 |  |
| 2026-12-28 12:04:51 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-28 12:04:33 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:56 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 12:03:53 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:43 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.42 | 🟢 Normal | -0.031 |  |
| 2026-12-28 12:03:38 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:15 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:04 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:47 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:42 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | -0.058 |  |
| 2026-12-28 12:02:40 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:35 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.031 |  |
| 2026-12-28 12:02:35 | Baddegama (Gin Ganga) | 1.79 | 🟢 Normal | -0.060 |  |
| 2026-12-28 12:02:25 | Hanwella (Kelani Ganga) | 1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-28 12:02:16 | Kuda Oya (Kirindi Oya) | 1.37 | 🟢 Normal | -0.011 |  |
| 2026-12-28 12:02:10 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-28 12:02:08 | Badalgama (Maha Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:08 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-28 12:01:42 | Magura (Kalu Ganga) | 2.82 | 🟢 Normal | -0.176 |  |
| 2026-12-28 12:01:37 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:32 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:22 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:07 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:03 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:00:13 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:00:12 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 12:02:10 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-28 12:03:56 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 12:03:15 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:32 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:00:13 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:07:31 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:37 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:04:33 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:40 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:08:48 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:06:43 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:05:53 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:43 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:07 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:04 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:12:34 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:03:53 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:47 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:02:08 | Badalgama (Maha Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:07:22 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:03 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:06:38 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:11:11 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:01:22 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:04:51 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-28 12:07:03 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-28 12:02:08 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-28 12:02:16 | Kuda Oya (Kirindi Oya) | 1.37 | 🟢 Normal | -0.011 |  |
| 2026-12-28 12:11:08 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.027 |  |
| 2026-12-28 12:02:35 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.031 |  |
| 2026-12-28 12:03:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.42 | 🟢 Normal | -0.031 |  |
| 2026-12-28 12:00:12 | Weraganthota (Mahaweli Ganga) | -1.26 | 🟢 Normal | -0.040 |  |
| 2026-12-28 12:02:25 | Hanwella (Kelani Ganga) | 1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-28 12:13:31 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | -0.053 |  |
| 2026-12-28 12:02:42 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | -0.058 |  |
| 2026-12-28 12:05:12 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.059 |  |
| 2026-12-28 12:02:35 | Baddegama (Gin Ganga) | 1.79 | 🟢 Normal | -0.060 |  |
| 2026-12-28 12:01:42 | Magura (Kalu Ganga) | 2.82 | 🟢 Normal | -0.176 |  |
| 2026-12-28 12:05:47 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -1.992 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)