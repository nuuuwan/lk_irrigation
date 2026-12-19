# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_07:03:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,547 measurements** from **39** stations.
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
| 2026-12-19 07:03:31 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:22 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:16 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:06 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:02:53 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | -0.001 |  |
| 2026-12-19 07:02:52 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:51 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:48 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-19 07:02:23 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:06 | Kithulgala (Kelani Ganga) | 2.04 | 🟢 Normal | 0.490 | 🔺 Rising |
| 2026-12-19 07:01:59 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.122 |  |
| 2026-12-19 07:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:01:57 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.046 |  |
| 2026-12-19 07:01:55 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:01:43 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:01:33 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 06:31:00 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.002 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 07:02:06 | Kithulgala (Kelani Ganga) | 2.04 | 🟢 Normal | 0.490 | 🔺 Rising |
| 2026-12-19 07:02:48 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-19 06:06:04 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-19 06:09:08 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-19 06:05:38 | Nagalagam Street (Kelani Ganga) | 0.44 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-19 06:06:44 | Panadugama (Nilwala Ganga) | 3.18 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-19 06:06:27 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-19 06:03:41 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 06:08:29 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 07:01:33 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 07:02:23 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:16 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:31 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:01:43 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 06:05:47 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:52 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 06:04:59 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 06:02:48 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:03:22 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 06:08:04 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 06:03:26 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:51 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 07:02:53 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | -0.001 |  |
| 2026-12-19 06:31:00 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.002 |  |
| 2026-12-19 06:08:40 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-19 06:05:10 | Padiyathalawa (Maduru Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-19 06:07:04 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-19 06:01:56 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | -0.010 |  |
| 2026-12-19 06:01:21 | Ellagawa (Kalu Ganga) | 4.85 | 🟢 Normal | -0.010 |  |
| 2026-12-19 07:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-19 06:05:41 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.011 |  |
| 2026-12-19 06:05:06 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.019 |  |
| 2026-12-19 07:03:06 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-19 07:01:55 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-19 06:03:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | -0.039 |  |
| 2026-12-19 07:01:57 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.046 |  |
| 2026-12-19 06:02:43 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | -0.060 |  |
| 2026-12-19 07:01:59 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.122 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)