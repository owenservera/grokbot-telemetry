# sandbox_telemetry_parse — 2026-12-17 08:24:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4548888 lines=9890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4435 |
| `process_role_sample` | 4435 |
| `store_fuse_start` | 1010 |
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
| `chromeBrowserPssKb` | {'int': 4435} |
| `chromeGpuPssKb` | {'int': 4435} |
| `chromeOtherPssKb` | {'int': 4435} |
| `chromeProcesses` | {'int': 4435} |
| `chromeProfiles` | {'int': 4435} |
| `chromeRendererMaxPssKb` | {'int': 4435} |
| `chromeRendererPssKb` | {'int': 4435} |
| `chromeRenderers` | {'int': 4435} |
| `chromeTabs` | {'int': 4435} |
| `chromeTabsProbedProfiles` | {'int': 4435} |
| `chromeUtilityPssKb` | {'int': 4435} |
| `desktopPssKb` | {'int': 4435} |
| `hostPssKb` | {'int': 4435} |
| `kind` | {'str': 4435} |
| `memAvailableKb` | {'int': 4435} |
| `memTotalKb` | {'int': 4435} |
| `otherPssKb` | {'int': 4435} |
| `processes` | {'int': 4435} |
| `pssFallbackProcesses` | {'int': 4435} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4435} |
| `boundedLogPssKb` | {'int': 4435} |
| `boxNodeOtherPssKb` | {'int': 4435} |
| `cookiePersistPssKb` | {'int': 4435} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4435} |
| `execDaemonWindowProcesses` | {'int': 4435} |
| `execDaemonWindowPssKb` | {'int': 4435} |
| `kind` | {'str': 4435} |
| `playwrightServerPssKb` | {'int': 4435} |
| `playwrightWorkerPssKb` | {'int': 4435} |
| `sandHostPssKb` | {'int': 4435} |
| `sessionSyncPssKb` | {'int': 4435} |
| `supervisorPssKb` | {'int': 4435} |
| `uaGovernorPssKb` | {'int': 4435} |
| `unrecognizedNodeProcesses` | {'int': 4435} |
| `unrecognizedNodePssKb` | {'int': 4435} |
| `webBotAuthPssKb` | {'int': 4435} |
| `windowRouterPssKb` | {'int': 4435} |
| `xfcePanelPssKb` | {'int': 4435} |
| `xvfbPssKb` | {'int': 4435} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1010} |
| `kind` | {'str': 1010} |
| `source` | {'str': 1010} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4435 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
