# sandbox_telemetry_parse — 2026-12-21 18:03:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6783244 lines=14711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6618 |
| `process_role_sample` | 6618 |
| `store_fuse_start` | 1463 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6618} |
| `chromeGpuPssKb` | {'int': 6618} |
| `chromeOtherPssKb` | {'int': 6618} |
| `chromeProcesses` | {'int': 6618} |
| `chromeProfiles` | {'int': 6618} |
| `chromeRendererMaxPssKb` | {'int': 6618} |
| `chromeRendererPssKb` | {'int': 6618} |
| `chromeRenderers` | {'int': 6618} |
| `chromeTabs` | {'int': 6618} |
| `chromeTabsProbedProfiles` | {'int': 6618} |
| `chromeUtilityPssKb` | {'int': 6618} |
| `desktopPssKb` | {'int': 6618} |
| `hostPssKb` | {'int': 6618} |
| `kind` | {'str': 6618} |
| `memAvailableKb` | {'int': 6618} |
| `memTotalKb` | {'int': 6618} |
| `otherPssKb` | {'int': 6618} |
| `processes` | {'int': 6618} |
| `pssFallbackProcesses` | {'int': 6618} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6618} |
| `boundedLogPssKb` | {'int': 6618} |
| `boxNodeOtherPssKb` | {'int': 6618} |
| `cookiePersistPssKb` | {'int': 6618} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6618} |
| `execDaemonWindowProcesses` | {'int': 6618} |
| `execDaemonWindowPssKb` | {'int': 6618} |
| `kind` | {'str': 6618} |
| `playwrightServerPssKb` | {'int': 6618} |
| `playwrightWorkerPssKb` | {'int': 6618} |
| `sandHostPssKb` | {'int': 6618} |
| `sessionSyncPssKb` | {'int': 6618} |
| `supervisorPssKb` | {'int': 6618} |
| `uaGovernorPssKb` | {'int': 6618} |
| `unrecognizedNodeProcesses` | {'int': 6618} |
| `unrecognizedNodePssKb` | {'int': 6618} |
| `webBotAuthPssKb` | {'int': 6618} |
| `windowRouterPssKb` | {'int': 6618} |
| `xfcePanelPssKb` | {'int': 6618} |
| `xvfbPssKb` | {'int': 6618} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1463} |
| `kind` | {'str': 1463} |
| `source` | {'str': 1463} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6618 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
