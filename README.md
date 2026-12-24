# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_02:31:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,755 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 02:31:26 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:30:53 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:26:58 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:21:18 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:18:14 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:13:22 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:10:29 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:09:13 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 02:09:13 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-25 02:08:55 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 02:08:53 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.003 |  |
| 2026-12-25 02:07:53 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -2.000 |  |
| 2026-12-25 02:07:25 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:07:19 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:07:18 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:07:17 | Urawa (Nilwala Ganga) | 1.09 | 🟢 Normal | -2.000 |  |
| 2026-12-25 02:05:16 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:05:04 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | 0.203 | 🔺 Rising |
| 2026-12-25 02:03:29 | Rathnapura (Kalu Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:03:26 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:03:24 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 02:03:18 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:03:06 | Manampitiya (Mahaweli Ganga) | 2.86 | 🟢 Normal | -0.050 |  |
| 2026-12-25 02:02:19 | Siyambalanduwa (Heda Oya) | 2.88 | 🟢 Normal | 1.715 | 🔺 Rising |
| 2026-12-25 02:02:18 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:02:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:02:02 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-25 02:01:06 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-25 02:01:05 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 02:02:19 | Siyambalanduwa (Heda Oya) | 2.88 | 🟢 Normal | 1.715 | 🔺 Rising |
| 2026-12-25 02:05:04 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | 0.203 | 🔺 Rising |
| 2026-12-25 02:02:02 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-25 01:10:56 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-25 02:09:13 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-25 01:05:43 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-25 00:05:27 | Panadugama (Nilwala Ganga) | 3.68 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-25 02:01:06 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 02:03:24 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 02:08:55 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 02:09:13 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 02:08:53 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.003 |  |
| 2026-12-25 02:07:25 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:18:14 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:31:26 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:02:21 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:03:18 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:26:58 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:05:26 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:07:19 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:02:18 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-25 01:01:50 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:13:22 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:03:26 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:21:18 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:03:29 | Rathnapura (Kalu Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:05:16 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-25 02:02:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 01:03:51 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | -0.005 |  |
| 2026-12-25 02:01:05 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-25 01:04:02 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-25 00:07:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | -0.023 |  |
| 2026-12-25 01:04:53 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-12-25 02:03:06 | Manampitiya (Mahaweli Ganga) | 2.86 | 🟢 Normal | -0.050 |  |
| 2026-12-25 00:08:35 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.136 |  |
| 2026-12-25 02:07:53 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -2.000 |  |

## River Water Level Charts by Station

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)