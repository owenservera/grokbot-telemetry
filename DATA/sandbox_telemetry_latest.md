# sandbox_telemetry_parse — 2026-12-18 12:07:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5785919 lines=12547
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5643 |
| `process_role_sample` | 5643 |
| `store_fuse_start` | 1251 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5643} |
| `chromeGpuPssKb` | {'int': 5643} |
| `chromeOtherPssKb` | {'int': 5643} |
| `chromeProcesses` | {'int': 5643} |
| `chromeProfiles` | {'int': 5643} |
| `chromeRendererMaxPssKb` | {'int': 5643} |
| `chromeRendererPssKb` | {'int': 5643} |
| `chromeRenderers` | {'int': 5643} |
| `chromeTabs` | {'int': 5643} |
| `chromeTabsProbedProfiles` | {'int': 5643} |
| `chromeUtilityPssKb` | {'int': 5643} |
| `desktopPssKb` | {'int': 5643} |
| `hostPssKb` | {'int': 5643} |
| `kind` | {'str': 5643} |
| `memAvailableKb` | {'int': 5643} |
| `memTotalKb` | {'int': 5643} |
| `otherPssKb` | {'int': 5643} |
| `processes` | {'int': 5643} |
| `pssFallbackProcesses` | {'int': 5643} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5643} |
| `boundedLogPssKb` | {'int': 5643} |
| `boxNodeOtherPssKb` | {'int': 5643} |
| `cookiePersistPssKb` | {'int': 5643} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5643} |
| `execDaemonWindowProcesses` | {'int': 5643} |
| `execDaemonWindowPssKb` | {'int': 5643} |
| `kind` | {'str': 5643} |
| `playwrightServerPssKb` | {'int': 5643} |
| `playwrightWorkerPssKb` | {'int': 5643} |
| `sandHostPssKb` | {'int': 5643} |
| `sessionSyncPssKb` | {'int': 5643} |
| `supervisorPssKb` | {'int': 5643} |
| `uaGovernorPssKb` | {'int': 5643} |
| `unrecognizedNodeProcesses` | {'int': 5643} |
| `unrecognizedNodePssKb` | {'int': 5643} |
| `webBotAuthPssKb` | {'int': 5643} |
| `windowRouterPssKb` | {'int': 5643} |
| `xfcePanelPssKb` | {'int': 5643} |
| `xvfbPssKb` | {'int': 5643} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1251} |
| `kind` | {'str': 1251} |
| `source` | {'str': 1251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5643 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
